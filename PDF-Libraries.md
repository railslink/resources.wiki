**HTML to PDF Conversion Alternatives**

wkhtmltopdf and its dependent libraries have been abandoned since 2020, making them unsafe choices for HTML to PDF conversion. As a result, developers need to consider alternative solutions that are actively maintained and provide reliable PDF generation capabilities.

## 1. **HTML based pdf generation**

### 1.a. Non-browser tooling
   - [sghtmltopdf](https://github.com/waka/sghtmltopdf)
   - [gotenberg](https://github.com/gotenberg/gotenberg)

### 1.b. Headless Chrome-based solutions**
   - [Grover](https://github.com/Studiosity/grover)
   - [Ferrum](https://github.com/rubycdp/ferrum)
   - [PagedJS](https://doppio.sh/blog/using-pagedjs-with-ruby-on-rails) (open-source alternative to PrinceXML, uses Puppeteer/Chromium)
   
## 2. **Non-HTML PDF generation**
   - [Prawn](https://rubygems.org/gems/prawn)
     - Pros: No external dependencies
     - Cons: Requires learning a new templating language

## 3. **Commercial solution**
   - [PrinceXML](https://www.princexml.com/) (expensive ~$3,800 for a 1-server license with 12 months upgrades and support)
     * [DocRaptor](https://docraptor.com/) SaaS/hosted offering of PrinceXML
   - [HexaPDF](https://hexapdf.gettalong.org) (AGPL!, but with commercial license offerings) Can do [form stuff](https://hexapdf.gettalong.org/documentation/interactive-forms/index.html)!

Choose based on your specific needs, budget, resource constraints, and willingness to learn new tools.

---

Honorable mentions:
- WickedPDF was great, but is wkhtmltopdf based.
- If the output can be considered book like then consider calibre.