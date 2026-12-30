<p align="center">
  <img src=".github/art/icon.png" alt="Image to Text OCR icon" width="96" height="96" />
</p>

<h1 align="center">Image to Text OCR</h1>

<p align="center">
  <strong>Extract and copy text from any image directly inside your browser.</strong><br />
  Live at <a href="https://copyfromimage.com">copyfromimage.com</a>. Powered by Tesseract.js WebAssembly with 103 OCR languages, multi-language detection, and zero image uploads.
</p>

<p align="center">
  <a href="https://copyfromimage.com">
    <img src="https://img.shields.io/badge/live-copyfromimage.com-4F46E5?logo=googlechrome&logoColor=white" alt="Open live app at copyfromimage.com" />
  </a>
  <a href="assets/scripts/ocr.ts">
    <img src="https://img.shields.io/badge/OCR-103%20languages-169B78" alt="103 supported OCR languages" />
  </a>
  <a href="#privacy-and-local-processing">
    <img src="https://img.shields.io/badge/privacy-100%25%20on--device-181D2C" alt="100 percent on-device processing" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/github/license/AlejandroAkbal/Image-to-Text-OCR" alt="AGPL-3.0 License" />
  </a>
</p>

## See it in action

<p align="center">
  <img
    src=".github/art/demo-preview.png"
    alt="Live screenshots from copyfromimage.com showing image paste and drag-and-drop on the left and recognized text with 95 percent confidence and one-click copy on the right"
    width="800"
  />
</p>

Paste a screenshot, drop a file, or pick an image. Recognition runs inside a browser worker and returns selectable text with a confidence score and one-click copy.

## Try it live

Open **[copyfromimage.com](https://copyfromimage.com)** in any modern desktop or mobile browser:

1. **Add an image:** Press `Ctrl+V` or `Cmd+V` to paste from your clipboard, drag and drop a file, or click **Upload an image**. Supported formats are JPEG, PNG, WebP, BMP, and PBM.
2. **Choose languages:** English is selected by default. Pick one or multiple languages from 103 supported options in `assets/scripts/ocr.ts` (including Spanish, French, German, Japanese, Korean, Simplified and Traditional Chinese, Arabic, Russian, Thai, and Vietnamese).
3. **Extract and copy:** Click **Extract Text**, check the confidence indicator (`>= 80` green, `50-79` amber, `< 50` red), and copy the result to your clipboard in one click.

## Privacy and local processing

- **Zero server uploads:** OCR executes through `tesseract.js` WebAssembly directly on your device. Images stay in browser memory and never touch an application backend.
- **Clean browser session:** The live site at [copyfromimage.com](https://copyfromimage.com) runs without cookies, tracking scripts, ads, or user accounts.
- **Auditable source:** The full client code is open source under AGPL-3.0 and can be self-hosted as a static site.

## Comparison with online OCR tools

| Feature | copyfromimage.com (this repo) | Typical free online OCR sites | Cloud Vision OCR APIs |
| :--- | :--- | :--- | :--- |
| **Where images are processed** | Locally in your browser (WebAssembly) | Uploaded to third-party servers | Uploaded to cloud API endpoints |
| **Languages** | 103 languages, multi-language selection | Usually 1 language per upload | 50 to 100+ languages |
| **Input methods** | Clipboard paste, drag and drop, file picker | File upload (often rate-limited) | Programmatic HTTP calls |
| **Sign-up or ads** | None | Ads, CAPTCHAs, or page limits | API key and billing required |
| **Self-hostable** | Yes (static Nuxt build, AGPL-3.0) | No | No |

## Self-hosting and development

Built with Nuxt 3, Vue 3, UnoCSS, Headless UI, and Tesseract.js 6. Requires Node.js 22 and pnpm 10.

```bash
git clone https://github.com/AlejandroAkbal/Image-to-Text-OCR.git
cd Image-to-Text-OCR
pnpm install
```

Start the local development server on `http://localhost:3000`:

```bash
pnpm dev
```

Generate a static bundle ready for Netlify, Cloudflare Pages, or any static file server:

```bash
pnpm generate
pnpm start:generate
```

Or build the Nuxt server output:

```bash
pnpm build
pnpm start
```

## Known limits

- The first OCR run downloads Tesseract.js WebAssembly core and trained data for the selected language(s) from the CDN; adding many languages to a single run increases load and recognition time.
- Accuracy depends on image clarity, contrast, and text size. Very blurry photos or dense handwriting score lower than crisp screenshots or scans.
- Because all computation happens on the user's device, large multi-megapixel images take longer on low-power phones.

## Community

<a href="https://www.producthunt.com/posts/image-to-text-2?utm_source=badge-featured&utm_medium=badge" target="_blank">
  <img src="https://api.producthunt.com/widgets/embed-image/v1/featured.svg?post_id=364590&theme=dark" alt="Image to Text featured on Product Hunt" width="250" height="54" />
</a>

## License

[AGPL-3.0](LICENSE)
