# cvs.py
import os
import re
import csv
import sys

# optional: set True if many resumes are scanned images (requires pytesseract + Tesseract installed)
USE_OCR = False

# ----------------- dependencies check -----------------
try:
    import pdfplumber
except Exception:
    print("Missing: pdfplumber. Do: pip install pdfplumber")
    sys.exit(1)

try:
    import phonenumbers
except Exception:
    print("Missing: phonenumbers. Do: pip install phonenumbers")
    sys.exit(1)

if USE_OCR:
    try:
        from PIL import Image
        import pytesseract
    except Exception:
        print("OCR requested but Pillow/pytesseract not installed. Do: pip install pillow pytesseract")
        sys.exit(1)

# ----------------- helper functions -----------------
COMMON_FALLBACK_REGIONS = ["US", "GB", "IN", "CA", "AU", "DE", "FR", "SG"]

TLD_TO_REGION = {
    "uk": "GB", "co.uk": "GB", "gb": "GB",
    "us": "US", "ca": "CA", "au": "AU", "in": "IN", "nz": "NZ",
    "de": "DE", "fr": "FR", "sg": "SG", "ie": "IE",
    "nl": "NL", "es": "ES", "it": "IT", "ch": "CH",
    "se": "SE", "no": "NO", "za": "ZA", "pk": "PK",
    "bd": "BD"
}

def extract_text_pdfplumber(path):
    text = ""
    try:
        with pdfplumber.open(path) as pdf:
            for page in pdf.pages:
                page_text = page.extract_text()
                if page_text:
                    text += page_text + "\n"
                else:
                    # fallback: join words in reading order (helps with columns)
                    try:
                        words = page.extract_words()
                        if words:
                            words_sorted = sorted(words, key=lambda w: (int(float(w.get("top",0))), int(float(w.get("x0",0)))))
                            line = " ".join(w["text"] for w in words_sorted)
                            text += line + "\n"
                    except Exception:
                        pass
    except Exception as e:
        print(f"ERROR: pdfplumber failed on {path}: {e}")
    return text

def ocr_pdf(path):
    text = ""
    try:
        import pdfplumber
        from PIL import Image
        import pytesseract
        with pdfplumber.open(path) as pdf:
            for page in pdf.pages:
                pil = page.to_image(resolution=150).original
                page_text = pytesseract.image_to_string(pil)
                if page_text:
                    text += page_text + "\n"
    except Exception as e:
        print(f"OCR error for {path}: {e}")
    return text

def guess_regions_from_text(text):
    text_low = text.lower()
    regions = set()
    emails = re.findall(r"[A-Za-z0-9._%+-]+@([A-Za-z0-9\.-]+\.[A-Za-z]{2,})", text)
    for dom in emails:
        dom = dom.lower()
        for tld in TLD_TO_REGION:
            if dom.endswith("." + tld) or dom == tld:
                region = TLD_TO_REGION[tld]
                if region:
                    regions.add(region)
    country_keywords = {
        "united kingdom": "GB", "uk": "GB", "england": "GB",
        "india": "IN", "canada": "CA", "australia": "AU",
        "united states": "US", "usa": "US", "singapore": "SG",
        "germany": "DE", "france": "FR", "pakistan": "PK", "bangladesh": "BD"
    }
    for k,v in country_keywords.items():
        if k in text_low:
            regions.add(v)
    return list(regions)

def find_phones(text, default_region="IN"):
    found = []
    seen = set()
    # explicit international form (+ or 00)
    plus_nums = re.findall(r"(?:\+|00)\d[\d\s\-\(\)]{6,}\d", text)
    for p in plus_nums:
        try:
            parsed = phonenumbers.parse(p, None)
            if phonenumbers.is_possible_number(parsed):
                e164 = phonenumbers.format_number(parsed, phonenumbers.PhoneNumberFormat.E164)
                if e164 not in seen:
                    found.append(e164); seen.add(e164)
        except Exception:
            raw = re.sub(r"\s+","",p)
            if raw not in seen:
                found.append(raw); seen.add(raw)

    regions = guess_regions_from_text(text)
    if default_region and default_region not in regions:
        regions.insert(0, default_region)
    for r in COMMON_FALLBACK_REGIONS:
        if r not in regions:
            regions.append(r)

    for region in regions:
        try:
            for match in phonenumbers.PhoneNumberMatcher(text, region):
                num = phonenumbers.format_number(match.number, phonenumbers.PhoneNumberFormat.E164)
                if num not in seen:
                    found.append(num); seen.add(num)
        except Exception:
            continue
    return found

def extract_skills_from_lines(lines):
    skill_headings = ["skill", "skills", "technical skills", "core competencies", "areas of expertise", "technologies"]
    skills = []
    for i, line in enumerate(lines):
        clean = line.strip().lower()
        if any(h in clean for h in skill_headings):
            if ":" in line:
                part = line.split(":",1)[1]
                candidates = re.split(r"[•,;\/\-\|]| and | & ", part)
                for c in candidates:
                    s = c.strip()
                    if s: skills.append(s)
                break
            for j in range(i+1, min(i+5, len(lines))):
                nxt = lines[j].strip()
                if not nxt: break
                candidates = re.split(r"[•\-\*•,;\/\|]| and | & ", nxt)
                for c in candidates:
                    s = c.strip()
                    if s: skills.append(s)
            break
    if not skills:
        candidates = re.findall(r"\b(Python|Java|C\+\+|C#|JavaScript|React|Node\.js|SQL|Django|Flask|HTML|CSS|Git|AWS|Azure|Docker|Kubernetes)\b",
                                " ".join(lines), flags=re.I)
        skills = list(dict.fromkeys([c.strip() for c in candidates]))
    return skills or None

def parse_resume_text(text):
    data = {"name": None, "emails": None, "phones": None, "skills": None}
    if not text or not text.strip():
        return data
    emails = re.findall(r"[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}", text)
    data["emails"] = list(dict.fromkeys(emails)) if emails else None
    phones = find_phones(text, default_region="IN")
    data["phones"] = phones if phones else None
    lines = [ln for ln in text.splitlines() if ln.strip()]
    name = None
    for ln in lines[:8]:
        cand = ln.strip()
        if len(cand) > 1 and ":" not in cand and "@" not in cand and not re.search(r"\d", cand) and len(cand.split()) <= 6:
            if not re.search(r"(resume|curriculum|objective|profile|experience|education)", cand, flags=re.I):
                name = cand
                break
    data["name"] = name
    data["skills"] = extract_skills_from_lines(lines)
    return data

# ----------------- main -----------------
def main():
    folder = "resumes"
    if not os.path.isdir(folder):
        print(f"ERROR: Folder not found: '{folder}'. Create it and put PDF files inside. Current dir: {os.getcwd()}")
        return

    files = [f for f in os.listdir(folder) if f.lower().endswith(".pdf")]
    print(f"INFO: Found {len(files)} PDF(s) in '{folder}'")
    if not files:
        print("INFO: No PDF files to process. Ensure files end with .pdf")
        return

    results = []
    for file in files:
        path = os.path.join(folder, file)
        print(f"\nProcessing: {file}")
        text = extract_text_pdfplumber(path)
        if not text.strip() and USE_OCR:
            print("-> No selectable text found, trying OCR...")
            text = ocr_pdf(path)
        if not text.strip():
            print("-> WARNING: No text extracted from this PDF.")
            parsed = {"name": None, "emails": None, "phones": None, "skills": None}
        else:
            parsed = parse_resume_text(text)
        parsed["file"] = file
        results.append(parsed)
        print("-> parsed:", parsed)

    out_csv = "output.csv"
    import pandas as pd
    df = pd.DataFrame(results)
    df.to_csv(out_csv, index=False)
    print(f"\nDone. Wrote results to: {os.path.abspath(out_csv)}")
    print("If phone numbers missing for some CVs, try setting USE_OCR=True and install Tesseract (scanned PDFs).")

if __name__ == "__main__":
    main()
