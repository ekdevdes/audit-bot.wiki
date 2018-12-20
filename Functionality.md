# Reporting Categories
* Performance
* Security
* Best Practices
* PWAs
* SEO

# Reporting Category Tasks
## Performance
1. First meaningful paint
2. First interactive
3. First contentful paint
4. Input latency
5. Insights 
   * Properly sized images
   * Avoid multiple page redirects
   * _Other stuff from the "Performance Audits" section of lighthouse_
6. PageSpeed (Google)
7. Page load time

## Security
8. XSS
9. JS Vulnerabilities
10. General Security
   * Audits from the Mozilla Observatory service

## Best Practices
11. Mixed HTTP/HTTPS
12. Avoid front end libraries with known vulnerabilities
13. Avoid deprecated APIs
14. No browsers errors logged to console
15. Utilization of [doiuse](https://github.com/anandthakker/doiuse)

## Accessiblity, PWA, SEO
16. Audits will come from lighthouse test

# Libraries to use for Reporting Category Tasks
* **1-5, 7, 11-14, 16** from [_Lighthouse_](https://www.npmjs.com/package/lighthouse) and/or [_Puppeteer_](https://www.npmjs.com/package/puppeteer)
* **8** from [_XSS Strike_](https://www.npmjs.com/package/puppeteer)
* **9** from `npm audit`
* **10** from [_Mozilla Observatory_](https://www.npmjs.com/package/observatory-cli)
* **6** from [_Google PageSpeed_](https://github.com/addyosmani/psi)
* **15** from [_doiuse_](https://github.com/anandthakker/doiuse)