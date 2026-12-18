```html
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CV — Nugroho</title>
  <style>
    :root {
      --primary: #1e3a8a;
      --surface: #f1f5f9;
      --border: #cbd5e1;
      --text: #0f172a;
      --muted: #475569;
      --bg: #ffffff;
    }

    @page {
      size: A4;
      margin: 9.5mm 13mm 9.5mm 13mm;
      background: var(--bg);
      @bottom-right { content: none; }
    }

    *, *::before, *::after { box-sizing: border-box; }
    html, body { margin: 0; padding: 0; background: transparent; }
    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      font-size: 10.5pt;
      line-height: 1.34;
      color: var(--text);
    }

    .header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 16px;
      padding-bottom: 7px;
      border-bottom: 2.5px solid var(--primary);
      margin-bottom: 8px;
    }
    .header-text { flex: 1; }
    h1 { font-size: 21pt; font-weight: 800; color: var(--primary); margin: 0 0 1px 0; line-height: 1.1; }
    .subtitle { font-size: 10.2pt; font-weight: 600; color: var(--text); margin: 0 0 4px 0; }
    .contact-grid { font-size: 9pt; color: var(--muted); line-height: 1.42; }
    .contact-grid a { color: var(--primary); text-decoration: none; font-weight: 600; }
    .photo { width: 66px; height: 88px; object-fit: cover; object-position: top; border-radius: 6px; border: 2px solid var(--border); flex-shrink: 0; }

    h2 {
      font-size: 10pt;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: var(--primary);
      border-bottom: 1.5px solid var(--border);
      padding-bottom: 2px;
      margin: 8.5px 0 5px 0;
      break-after: avoid;
    }

    p { margin: 0 0 3px 0; font-size: 9.5pt; }
    ul { margin: 1.5px 0 0 0; padding-left: 15px; }
    li { margin-bottom: 1.5px; font-size: 9.2pt; }

    .exp-item { margin-bottom: 5px; break-inside: avoid; }
    .exp-head { display: flex; justify-content: space-between; align-items: baseline; gap: 10px; }
    .exp-title { font-size: 9.6pt; font-weight: 700; color: var(--text); }
    .exp-company { font-size: 9pt; color: var(--muted); font-weight: 600; margin: 0 0 3px 0; }
    .exp-dur { font-size: 9pt; font-weight: 700; color: var(--primary); white-space: nowrap; }

    .proj-item {
      background: var(--surface);
      border-left: 3.5px solid var(--primary);
      border-radius: 4px;
      padding: 6px 10px;
      margin-bottom: 5px;
      break-inside: avoid;
    }
    .proj-title { font-size: 9.5pt; font-weight: 700; color: var(--text); }
    .proj-link { font-size: 8.6pt; color: var(--primary); text-decoration: underline; overflow-wrap: anywhere; }
    .proj-meta { font-size: 8.6pt; font-weight: 600; color: var(--muted); margin: 1px 0 2px 0; }

    .two-col { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
    .skill-box h3 { font-size: 9.2pt; font-weight: 700; color: var(--text); margin: 0 0 2px 0; }
    .skill-box p { font-size: 8.9pt; color: var(--muted); line-height: 1.35; margin: 0; }

    .edu-list { display: grid; grid-template-columns: 1fr 1fr; gap: 3px 16px; font-size: 9pt; }
    .edu-item { display: flex; justify-content: space-between; gap: 6px; padding: 1.5px 0; border-bottom: 1px dotted var(--border); }
    .edu-name { font-weight: 600; color: var(--text); }
    .edu-year { color: var(--primary); font-weight: 600; white-space: nowrap; }

    @media screen {
      html, body { background: #e2e8f0; }
      body { padding: 16px 12px 32px; }
      .toolbar {
        max-width: 794px;
        margin: 0 auto 12px auto;
        display: flex;
        justify-content: space-between;
        align-items: center;
        gap: 10px;
        background: #ffffff;
        padding: 10px 14px;
        border-radius: 10px;
        box-shadow: 0 2px 8px rgba(15, 23, 42, 0.08);
      }
      .toolbar-label { font-size: 9.5pt; font-weight: 600; color: #334155; }
      .btn-print {
        background: #1e3a8a;
        color: #ffffff;
        border: none;
        padding: 8px 14px;
        border-radius: 8px;
        font-size: 9.5pt;
        font-weight: 600;
        cursor: pointer;
      }
      .btn-print:hover { background: #1e40af; }
      main {
        max-width: 794px;
        margin: 0 auto;
        background: #ffffff;
        padding: 28px 34px;
        border-radius: 10px;
        box-shadow: 0 6px 24px rgba(15, 23, 42, 0.12);
      }
    }
    @media screen and (max-width: 600px) {
      main { padding: 18px 16px; }
      .header { flex-direction: column-reverse; align-items: flex-start; }
      .two-col, .edu-list { grid-template-columns: 1fr; }
    }
    @media print {
      .no-print { display: none !important; }
      main { max-width: none; padding: 0; box-shadow: none; }
    }
  </style>
</head>
<body data-page-fill="natural">
<div class="toolbar no-print">
    <span class="toolbar-label">CV Nugroho — Siap Cetak / Simpan PDF</span>
    <button type="button" class="btn-print" onclick="window.print()">Simpan / Cetak PDF</button>
  </div>
  <main>
    <header class="header">
      <div class="header-text">
        <h1>Nugroho</h1>
        <p class="subtitle">Operasional &amp; Manajemen Gerai F&amp;B · Kreator Solusi Web (AI-Assisted)</p>
        <div class="contact-grid">
          Bekasi, 02 Februari 1988 &nbsp;|&nbsp; WhatsApp: <strong>0812-1988-9052</strong><br />
          Email: <a href="mailto:nugrohoinu660@gmail.com">nugrohoinu660@gmail.com</a> &nbsp;|&nbsp; Portofolio: <strong>ienu design</strong>
        </div>
      </div>
      <img class="photo" src="data:image/jpeg;base64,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omN1cmx4LXNlbGYjanVtYmY9YzJwYS5hc3NlcnRpb25zL2MycGEuaW5ncmVkaWVudC52M2RoYXNoWCBDz0EFJn7uvMHSBBy3UTXMLwBhbHgn7YgnufvOe1g5lqJjdXJseCpzZWxmI2p1bWJmPWMycGEuYXNzZXJ0aW9ucy9jMnBhLmFjdGlvbnMudjJkaGFzaFggWsQ+PDr/YhKf68EO/9Z0jEOdUV9rh+H2iXFDI7nGqlyiY3VybHgpc2VsZiNqdW1iZj1jMnBhLmFzc2VydGlvbnMvYzJwYS5oYXNoLmRhdGFkaGFzaFgg4Rt91epkWQlHN9racnUdOCQeS+vVsvwkTQijEi2cR4Fpc2lnbmF0dXJleBlzZWxmI2p1bWJmPWMycGEuc2lnbmF0dXJlY2FsZ2ZzaGEyNTYAAAM2anVtYgAAAClqdW1kYzJhcwARABCAAACqADibcQNjMnBhLmFzc2VydGlvbnMAAAAAnGp1bWIAAAAoanVtZGNib3IAEQAQgAAAqgA4m3EDYzJwYS5oYXNoLmRhdGEAAAAAbGNib3KkamV4Y2x1c2lvbnOBomVzdGFydBRmbGVuZ3RoGRjKY2FsZ2ZzaGEyNTZkaGFzaFggWcvuVQsZbJhnqQyxn2BS9aPlaG8liBfrbRae5zeeM4tjcGFkTgAAAAAAAAAAAAAAAAAAAAAB+Gp1bWIAAAApanVtZGNib3IAEQAQgAAAqgA4m3EDYzJwYS5hY3Rpb25zLnYyAAAAAcdjYm9yoWdhY3Rpb25zgqRmYWN0aW9ubGMycGEuY3JlYXRlZGtkZXNjcmlwdGlvbnggQ3JlYXRlZCBieSBHb29nbGUgR2VuZXJhdGl2ZSBBSS5xZGlnaXRhbFNvdXJjZVR5cGV4Rmh0dHA6Ly9jdi5pcHRjLm9yZy9uZXdzY29kZXMvZGlnaXRhbHNvdXJjZXR5cGUvdHJhaW5lZEFsZ29yaXRobWljTWVkaWFqcGFyYW1ldGVyc6FraW5ncmVkaWVudHOBomN1cmx4LXNlbGYjanVtYmY9YzJwYS5hc3NlcnRpb25zL2MycGEuaW5ncmVkaWVudC52M2RoYXNoWCBDz0EFJn7uvMHSBBy3UTXMLwBhbHgn7YgnufvOe1g5lqNmYWN0aW9ua2MycGEuZWRpdGVka2Rlc2NyaXB0aW9ueChBcHBsaWVkIGltcGVyY2VwdGlibGUgU3ludGhJRCB3YXRlcm1hcmsucWRpZ2l0YWxTb3VyY2VUeXBleEZodHRwOi8vY3YuaXB0Yy5vcmcvbmV3c2NvZGVzL2RpZ2l0YWxzb3VyY2V0eXBlL3RyYWluZWRBbGdvcml0aG1pY01lZGlhAAAAcWp1bWIAAAAsanVtZGNib3IAEQAQgAAAqgA4m3EDYzJwYS5pbmdyZWRpZW50LnYzAAAAAD1jYm9yomxyZWxhdGlvbnNoaXBnaW5wdXRUb2tkZXNjcmlwdGlvbnJJbnB1dCBpbmdyZWRpZW50IDAAAB5yanVtYgAAAEdqdW1kYzJtYQARABCAAACqADibcQN1cm46YzJwYTphMWJiODliNC0zYjcwLTE0YzYtNWY2MS00ZTlmYmUyM2ZlM2EAAAAS/mp1bWIAAAAoanVtZGMyY3MAEQAQgAAAqgA4m3EDYzJwYS5zaWduYXR1cmUAAAASzmNib3LShFkGKKIBJhghglkDPDCCAzgwggK/oAMCAQICEx8xsI0jAqQCOSpb2Yip63Ul4oIwCgYIKoZIzj0EAwMwUTELMAkGA1UEBhMCVVMxEzARBgNVBAoMCkdvb2dsZSBMTEMxLTArBgNVBAMMJEdvb2dsZSBDMlBBIE1lZGlhIFNlcnZpY2VzIDFQIElDQSBHMzAeFw0yNjA3MjcyMTA1MjhaFw0yNzA3MjIyMTA1MjdaMGsxCzAJBgNVBAYTAlVTMRMwEQYDVQQKEwpHb29nbGUgTExDMRwwGgYDVQQLExNHb29nbGUgU3lzdGVtIDkwMjkxMSkwJwYDVQQDEyBHb29nbGUgTWVkaWEgUHJvY2Vzc2luZyBTZXJ2aWNlczBZMBMGByqGSM49AgEGCCqGSM49AwEHA0IABEJlut2eD5gouD3lY28WPFJAiZ9BCYwbvVITA4bST3HcadCdj8/mQPZt9BDF0VAoAAYN0BtHkTdMzythjSmNCT6jggFaMIIBVjAOBgNVHQ8BAf8EBAMCBsAwHwYDVR0lBBgwFgYIKwYBBQUHAwQGCisGAQQBg+heAg
