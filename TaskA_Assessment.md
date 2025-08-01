# Web Development Internship – Task A Submission

Candidate Details
**Name:** M. Subramanian  
**GitHub:** [https://github.com/Subramanian2004](https://github.com/Subramanian2004)

Task: Analyze "Best Boarding Schools in Hyderabad" Page (Edu123)

Search Query on Google:  
 `Best Boarding Schools in Hyderabad`  
Selected Result: 
  Edu123 (organic search result, not sponsored)

Page Load Speed Assessment :

**Tools Used:**
- [Google PageSpeed Insights](https://pagespeed.web.dev/)
- [GTMetrix](https://gtmetrix.com)

| Platform | Performance Score | Fully Loaded Time | Grade |
|----------|-------------------|-------------------|--------|
| Desktop  | 63 / 100          | 5.6 seconds       | D (65%) |
| Mobile   | 41 / 100          | N/A               | N/A    |

"Top Issues Identified":
- Render-blocking JavaScript and CSS
- No lazy loading of images
- High initial server response time
- No compression (GZIP/Brotli) detected

Image Optimization Review
- Images are not served in next-gen formats like **WebP**
- No **compression** applied to reduce file size
- Missing `loading="lazy"` on non-critical images

Suggestions:
- Convert images to WebP or AVIF
- Use tools like **TinyPNG** or **Squoosh** for compression
- Implement `lazy` loading to delay offscreen image loading

Technical Issues in Code & Functionality
- CSS/JS files are **not minified**
- External fonts are loaded without `preconnect` or `preload`
- No use of `async` or `defer` in `<script>` tags
- Unused JavaScript code increases payload
- CLS (Cumulative Layout Shift) observed on mobile view

Suggestions:
- Minify and bundle CSS & JS
- Use `async` and `defer` for non-blocking scripts
- Optimize font delivery using preload
- Use a CDN for static resources and apply caching headers

General Development Recommendations
- Enable **GZIP/Brotli** server-side compression
- Use a **CDN** to serve static assets
- Add proper **alt text** for accessibility
- Improve semantic HTML structure and headings
- Strengthen **SEO** with proper meta tags and structured data

Conclusion:
This assignment helped me analyze web performance and apply real-world optimization strategies. Thank you for the opportunity.

Submitted via Email: 
`assignmenttask360@gmail.com`  
Subject:`Web Development Internship`

