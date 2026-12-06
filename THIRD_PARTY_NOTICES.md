# Third-party notices

This project includes data derived from the following open-source project.

## Indonesia-Postal-Code

- Source: https://github.com/pentagonal/Indonesia-Postal-Code
- Used for: the village-level postal code table (`KELT`) in `index.html`
- License: MIT

```
MIT License

Copyright (c) 2017 Pentagonal

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Related source (credit)

- [edwin/database-kodepos-seluruh-indonesia](https://github.com/edwin/database-kodepos-seluruh-indonesia/): its README describes a postal code list from PT Pos Indonesia (August 2015) with 81,248 records. The Indonesia-Postal-Code dataset above also contains 81,248 areas. A row-by-row comparison (December 2026) found 97.4% of rows identical (sub-district, district, postal code), no conflicting postal codes among matching names, and 100% identical rows for Jakarta and South Tangerang, the areas used here. This suggests a common origin, but the upstream README does not state where its data comes from, so the origin is not confirmed. This project does not use code or data from that repository directly, and that repository has no license file.

The upstream README points to BPS (Badan Pusat Statistik) and Pos Indonesia pages as references but does not state where its data comes from. This project does not claim ownership of, or an official source for, the underlying data. Postal codes shown here are inferred and may be incorrect.
