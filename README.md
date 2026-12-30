# BuildTech Daily

Shafin labarai da koyon Building Technology cikin Hausa. An gina shi da Astro 5, static output, responsive CSS, SEO metadata, sitemap, structured data, da Decap CMS.

## Abubuwan da ake buƙata
- Node.js 20 ko sama da haka
- Git da GitHub account
- Netlify account (ana ba da shawarar Netlify domin CMS ɗin Decap ya yi aiki kai tsaye da Git Gateway)

## Gwada a kwamfuta
```bash
npm install
npm run dev
```
Buɗe adireshin da Astro ya nuna, yawanci `http://localhost:4321`.

## Gina shafin
```bash
npm run check
npm run build
npm run preview
```
Ana fitar da shafin zuwa `dist/`.

## Tura zuwa Netlify (CMS yana aiki)
1. Saka wannan project a GitHub repository.
2. A Netlify, zaɓi **Add new site → Import an existing project**, haɗa GitHub repo.
3. Build command: `npm run build`; publish directory: `dist`.
4. A Netlify Site configuration → Identity, kunna Identity.
5. A Identity → Registration, zaɓi Invite only ko Open (Invite only ya fi aminci).
6. A Identity → Services → Git Gateway, kunna Git Gateway.
7. Ƙara admin account daga Identity → Invite users; karɓi gayyata sannan shiga `/admin/`.
8. CMS yana ba da damar ƙirƙira, gyarawa, gogewa da wallafa articles. Editorial workflow yana amfani da Git branches/PR.
9. Idan ka yi amfani da custom domain, saita `buildtechdaily.com` a Netlify Domain management sannan ka bi umarnin DNS na Netlify.

**Muhimmi:** Netlify Identity da Git Gateway su ne backend na CMS da aka saita a `public/admin/config.yml`. Kada ka bar rajistar admin a buɗe ga kowa idan ba ka buƙata.

## Vercel
Shafin Astro na iya deploy a Vercel:
1. Import GitHub repo a Vercel.
2. Framework preset Astro, build command `npm run build`, output `dist`.
3. Ƙara custom domain a Vercel Domains.
4. **CMS caveat:** `/admin/` yana buƙatar Netlify Identity/Git Gateway a wannan sigar. Don Vercel, dole ne a maye gurbin Decap backend da GitHub OAuth backend mai OAuth service da aka host da shi, ko a haɗa CMS na waje. Kada a saka GitHub access token a cikin browser.

## SEO da domain
- An saita canonical domain `https://buildtechdaily.com` a `astro.config.mjs` da SEO metadata. Idan domain ɗin ya bambanta, canza `site` da `SITE.url`.
- Astro sitemap integration yana samar da `sitemap-index.xml`; akwai kuma `/sitemap.xml` na articles da muhimman shafuka.
- `robots.txt` yana nuna sitemap.
- Articles suna da Article JSON-LD schema.
- Bayan deploy, ƙara domain a Google Search Console, tabbatar da mallaka, sannan ka aika sitemap.

## Google AdSense
1. Jira har sai kana da AdSense account da publisher ID daga Google.
2. Ƙara `PUBLIC_ADSENSE_CLIENT=ca-pub-...` da `PUBLIC_ADSENSE_SLOT=...` (lambar ad unit da Google ya ba ka) a Netlify/Vercel environment variables.
3. Sake deploy. Ad units za su yi amfani da responsive auto format.
4. Saka ainihin seller record ɗin da Google ya ba ka a `public/ads.txt`. Kada ka yi amfani da misalin ID.
5. Yi amfani da shafin privacy da bayanan cookies da suka dace da ainihin kayan da ka kunna.

Wannan project **AdSense-ready** ne kawai; ba ya nufin an amince da shafin. Google ne ke yanke hukuncin amincewa. Ka tabbatar da cewa kana da isassun labarai na asali, ingantaccen bayani game da marubuta, hanyoyin tuntuɓa, da duk buƙatun Google kafin nema.

## CMS da articles
Articles suna cikin `src/content/articles/*.md`. Frontmatter fields:
- `title`, `description`, `pubDate`, `category`, `author`, `featured`, `tags`.
Za ka iya ƙara articles ta CMS ko ƙara Markdown ta Git.

## Forms
Contact form an saita shi don Netlify Forms. Idan deploy a Vercel, haɗa shi da form provider ko API endpoint kafin amfani.

## Tsaro / sauri
- Static HTML pages, ƙananan CSS da JavaScript, lazy-by-default browser rendering, da babu client framework mai nauyi.
- Security headers suna cikin `netlify.toml`.
- Kafin production, yi gwajin accessibility, Lighthouse, da tabbatar da duk links da fom.
