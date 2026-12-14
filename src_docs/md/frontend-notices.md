---
this_file: src_docs/md/frontend-notices.md
---

# Frontend notices

The [browser-component record](assets/current-frontend-notices.json) binds the fly-january 0.2.1 and MaterialX 10.1.8 browser assets to exact upstream notices, package archives and source maps. The existing catalogue and third-party product terms remain unchanged.

The [English-only omission manifest](assets/english-search-omissions.json) binds all 35 unused lunr-languages 1.20.0 helpers, including Wordcut and TinySegmenter. The build rejects theme/search-language, corpus, vendor-set/hash and local HTML-reference drift before removing them. Nine core MaterialX assets remain, including two stylesheets with rem lengths rescaled by Fly. Historical complete outputs remain recovery evidence; omitted helpers are not represented as currently distributed or relicensed.

The main source map retains 211 preferred sources, including 128 exact NPM source matches; the worker map retains 13 sources, including Lunr 2.3.9. The exact clipboard distribution embeds its dependencies; select, good-listener and delegate retain their upstream README MIT link and Zeno Rocha attribution, without invented standalone licence text or dates. CSS maps retain source names without embedded source bodies.

Material Design icons retain the Pictogrammers notice and Apache 2.0 icon terms or specifically stated underlying terms; code is MIT. Font Awesome Free retains Fonticons attribution and CC-BY 4.0 terms. Octicons retains GitHub's MIT notice; Lucide retains ISC and inherited notices. Of 44 observed SVG path tuples, 42 match installed icons exactly. Two optimized CSS tuples have source attribution: Lucide focus/download in the pinned SCSS. This does not assert equivalence of all SVG geometry.

Fly supplies the local stylesheets and scripts in `assets/fly/`. The FontLab menu and footer script, Adobe Fonts, Google Material Symbols and PhotoSwipe 5.4.4 load from external services. The site distributes no font binaries.

| Component / retained terms    | Version        | Exact full notice or upstream README licence section                                                                                               |
| ----------------------------- | -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| clipboard                     | 2.0.11         | [LICENSE.txt](assets/current-frontend/clipboard/LICENSE.txt)                                                                                       |
| tiny-emitter                  | 2.1.0          | [LICENSE.txt](assets/current-frontend/tiny-emitter/LICENSE.txt)                                                                                    |
| escape-html                   | 1.0.3          | [LICENSE.txt](assets/current-frontend/escape-html/LICENSE.txt)                                                                                     |
| focus-visible                 | 5.2.1          | [LICENSE.md.txt](assets/current-frontend/focus-visible/LICENSE.md.txt)                                                                             |
| rxjs                          | 7.8.2          | [LICENSE.txt.txt](assets/current-frontend/rxjs/LICENSE.txt.txt)                                                                                    |
| tslib                         | 2.7.0          | [LICENSE.txt.txt](assets/current-frontend/tslib/LICENSE.txt.txt); [CopyrightNotice.txt.txt](assets/current-frontend/tslib/CopyrightNotice.txt.txt) |
| lunr                          | 2.3.9          | [LICENSE.txt](assets/current-frontend/lunr/LICENSE.txt)                                                                                            |
| material-design-color         | 2.3.2          | [LICENSE.txt](assets/current-frontend/material-design-color/LICENSE.txt)                                                                           |
| @mdi/svg                      | 7.4.47         | [LICENSE.txt](assets/current-frontend/@mdi-svg/LICENSE.txt)                                                                                        |
| @fortawesome/fontawesome-free | 7.1.0          | [LICENSE.txt.txt](assets/current-frontend/@fortawesome-fontawesome-free/LICENSE.txt.txt)                                                           |
| @primer/octicons              | 19.25.0        | [LICENSE.txt](assets/current-frontend/@primer-octicons/LICENSE.txt)                                                                                |
| lucide-static                 | 1.11.0         | [LICENSE.txt](assets/current-frontend/lucide-static/LICENSE.txt)                                                                                   |
| select                        | 1.1.2          | [readme.md.txt](assets/current-frontend/select/readme.md.txt)                                                                                      |
| good-listener                 | 1.2.2          | [readme.md.txt](assets/current-frontend/good-listener/readme.md.txt)                                                                               |
| delegate                      | 3.2.0          | [readme.md.txt](assets/current-frontend/delegate/readme.md.txt)                                                                                    |
| MaterialX                     | 10.1.8         | [materialx-10.1.5-LICENSE.txt](assets/current-frontend/retained/materialx-10.1.5-LICENSE.txt)                                                      |
| fly-january                   | 0.2.1          | [apache-2.0.txt.txt](assets/current-frontend/retained/apache-2.0.txt.txt)                                                                          |
| Previous theme                | archived terms | [cc-by-4.0.txt.txt](assets/current-frontend/retained/cc-by-4.0.txt.txt)                                                                            |
| Previous theme                | archived terms | [w3c-focus-visible.txt.txt](assets/current-frontend/retained/w3c-focus-visible.txt.txt)                                                            |
| Previous theme                | archived terms | [mit-basecoat-css.txt.txt](assets/current-frontend/retained/mit-basecoat-css.txt.txt)                                                              |
| Previous theme                | archived terms | [mit-daisyui.txt.txt](assets/current-frontend/retained/mit-daisyui.txt.txt)                                                                        |
| Previous theme                | archived terms | [mit-tailwindcss.txt.txt](assets/current-frontend/retained/mit-tailwindcss.txt.txt)                                                                |
| Previous theme                | archived terms | [ofl-roboto.txt.txt](assets/current-frontend/retained/ofl-roboto.txt.txt)                                                                          |
| Previous theme                | archived terms | [ofl-robotomono.txt.txt](assets/current-frontend/retained/ofl-robotomono.txt.txt)                                                                  |
