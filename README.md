# Micro-Frontend Resources

[![Check links](https://github.com/billyjov/microfrontend-resources/actions/workflows/check-links.yml/badge.svg)](https://github.com/billyjov/microfrontend-resources/actions/workflows/check-links.yml)

A curated list of resources about micro-frontends: specifications and documentation, articles, talks, books, frameworks and tooling, and peer-reviewed research. Links are checked automatically every week.

If you find this list useful, please give it a ⭐ to help others discover it. To reference it in academic work, use the citation metadata in [`CITATION.cff`](CITATION.cff).

## Contents

- [Start here](#start-here)
- [Websites and documentation](#websites-and-documentation)
- [Articles and blog posts](#articles-and-blog-posts)
- [Talks](#talks)
- [Books](#books)
- [Videos and courses](#videos-and-courses)
- [Frameworks and libraries](#frameworks-and-libraries)
- [Research papers](#research-papers)
- [Theses](#theses)
- [Examples and proofs of concept](#examples-and-proofs-of-concept)
- [Community](#community)
- [Other lists](#other-lists)
- [Contributing](#contributing)

## Start here

New to micro-frontends? Read these first.

- [Micro Frontends](https://martinfowler.com/articles/micro-frontends.html) by Cam Jackson (martinfowler.com) — the canonical introduction to the pattern, its integration approaches and trade-offs.
- [Micro Frontends — extending the microservice idea to frontend development](https://micro-frontends.org/) by Michael Geers — concepts and examples based on Web Components.
- [Micro frontends](https://www.thoughtworks.com/radar/techniques/micro-frontends) and [Micro frontend anarchy](https://www.thoughtworks.com/radar/techniques/micro-frontend-anarchy) — Thoughtworks Technology Radar entries.
- [Understanding and implementing micro-frontends on AWS](https://docs.aws.amazon.com/prescriptive-guidance/latest/micro-frontends-aws/introduction.html) — AWS Prescriptive Guidance covering decomposition, composition, routing and governance.
- [Micro-frontends decisions framework](https://medium.com/@lucamezzalira/micro-frontends-decisions-framework-ebcd22256513) by Luca Mezzalira — four key decisions: identify, compose, route, communicate.
- [You probably don't need a micro-frontend](https://blog.scottlogic.com/2021/02/17/probably-dont-need-microfrontends.html) by Colin Eberhardt — a useful counterweight before you commit.

## Websites and documentation

- [microfrontend.dev](https://microfrontend.dev/) — micro-frontends and composable frontend architectures, by Natalia Venditto.
- [microfrontends.info](https://microfrontends.info/) — articles on micro-frontends by Rany ElHousieny.
- [Module Federation](https://module-federation.io/) — official documentation for Module Federation 2.0 ([announcement](https://module-federation.io/blog/announcement.html)).
- [Module Federation in webpack](https://webpack.js.org/concepts/module-federation/) — the original webpack 5 concept documentation.
- [Native Federation](https://native-federation.com/) — Module Federation-style composition built on web standards (ES modules and import maps).
- [single-spa documentation](https://single-spa.js.org/docs/getting-started-overview/) — the router and orchestrator for micro-frontends.
- [Nx with Module Federation](https://nx.dev/docs/technologies/module-federation/introduction) — monorepo tooling for building and deploying federated applications.
- [Next.js Multi-Zones](https://nextjs.org/docs/app/guides/multi-zones) — composing several Next.js applications under one domain.
- [Vercel Microfrontends](https://vercel.com/docs/microfrontends) — platform-level routing for multiple projects on one domain.
- [Micro Frontends Conference](https://conference.microfrontends.cloud/) — yearly online conference dedicated to micro-frontends.

<div align="right"><b><a href="#contents">↥ Back to top</a></b></div>

## Articles and blog posts

### 2026

- [Netflix Micro-Frontends Architecture Lessons – Implementation Guide](https://hashbyt.com/blog/netflix-micro-frontends-architecture-transformation-2026) by Parth G
- [Micro-Frontends with Next.js: a chapter-by-chapter guide, from when they're worth it to runtime loading, routing, failure isolation and testing](https://kadhar.dev/blog/when-micro-frontends-are-worth-it) by Kadharmoideen Fadurudeen

### 2025

- [Beyond the Monolith: Our Angular App's Journey to Microfrontends](https://medium.com/@bhuvaneshwari-balasubramanian/beyond-the-monolith-our-angular-apps-journey-to-microfrontends-2afe15996aae) by Bhuvaneshwari Balasubramanian

### 2024

- [How Vercel adopted microfrontends](https://vercel.com/blog/how-vercel-adopted-microfrontends) — Vercel Blog
- [How Micro-Frontends are reshaping Modern Web Architecture](https://lucamezzalira.medium.com/how-micro-frontends-are-reshaping-modern-web-architecture-0259ce7dfb7f) by Luca Mezzalira
- [Micro Frontends: Comparing Leading Frameworks](https://medium.com/outreach-prague/micro-frontends-comparing-leading-frameworks-cb54cd9f7a03) by Oleksandr Ovcharov
- [Enhance your Composable Frontend Architecture with Micro-Frontends](https://www.mia-platform.eu/blog/composable-frontend) by Mia-Platform Team
- [Angular micro frontends — a modern approach to complex app development](https://angular.love/angular-micro-frontends-a-modern-approach-to-complex-app-development) by Mateusz Basiński
- [Announcing Native Federation for Angular 17.1](https://www.angulararchitects.io/en/blog/announcing-native-federation-for-angular-17-1/) by Manfred Steyer

### 2023

- [Everything You Need to Know About Micro Frontends](https://newsletter.systemdesign.one/p/micro-frontends) by Neo Kim
- [Understanding Module Federation: A Deep Dive](https://scriptedalchemy.medium.com/understanding-webpack-module-federation-a-deep-dive-efe5c55bf366) by Zack Jackson
- [Module Federation Shared API](https://dev.to/infoxicator/module-federation-shared-api-ach) by Ruben Casas
- [Micro Frontend Architecture: Helping you move from theory to practice with our workshop](https://nearform.com/insights/micro-frontend-architecture-helping-you-move-from-theory-to-practice-with-our-workshop/) by Mateja Ristic and Ruslan Bredikhin
- [React Micro Frontends with Module Federation](https://nearform.com/insights/react-micro-frontends-module-federation/) by Matteo Pietro Dazzi
- [Micro Frontends with Modern Angular – Part 1: Standalone and esbuild](https://www.angulararchitects.io/en/blog/micro-frontends-with-modern-angular-part-1-standalone-and-esbuild/) by Manfred Steyer
- [Micro Frontends with Modern Angular – Part 2: Multi-Version and Multi-Framework Solutions with Angular Elements and Web Components](https://www.angulararchitects.io/en/blog/micro-frontends-with-modern-angular-part-2-multi-version-and-multi-framework-solutions-with-angular-elements-and-web-components/) by Manfred Steyer

### 2022

- [Cloudflare Workers and micro-frontends: made for one another](https://blog.cloudflare.com/better-micro-frontends/) — Cloudflare Blog
- [Incremental adoption of micro-frontends with Cloudflare Workers](https://blog.cloudflare.com/fragment-piercing/) — Cloudflare Blog
- [Multi-Framework and -Version Micro Frontends with Module Federation: Your 4 Steps Guide](https://www.angulararchitects.io/blog/multi-framework-and-version-micro-frontends-with-module-federation-your-4-steps-guide/) by Manfred Steyer
- [The Micro-Frontends future](https://lucamezzalira.com/2022/03/01/the-micro-frontends-future/) by Luca Mezzalira
- [Integration of dot js Frameworks to Micro Frontend](https://www.xenonstack.com/blog/js-integration-micro-frontend) by Navdeep Singh Gill
- [The Complete Guide to Micro Frontend with React.js](https://dev.to/devsmitra/the-complete-guide-to-micro-frontend-with-reactjs-for-2022-36b2) by Rahul Sharma

### 2021

- [Micro Frontends: from Fragments to Renderers (Part 1)](https://engineering.zalando.com/posts/2021/03/micro-frontends-part1.html) — Zalando Engineering
- [Frontends with Microservices – Why the choice of frontend architecture also impacts team collaboration](https://www.otto.de/jobs/en/blogs/techblog/frontends-with-microservices/) by A. Fleischer and H. Schröder
- [Farewell, AngularJS: A study in UI legacy migrations](https://www.thoughtworks.com/insights/articles/farewell-angularjs) — Thoughtworks
- [Micro Frontend Architecture and Best Practices](https://www.xenonstack.com/insights/micro-frontend-architecture) — XenonStack
- [Micro-frontend Architectures on AWS](https://aws.amazon.com/de/blogs/architecture/micro-frontend-architectures-on-aws/) by Bryant Bost
- [An Introduction to Micro-Frontends in Enterprise Applications (part 1)](https://hackernoon.com/an-introduction-to-micro-frontends-in-enterprise-applications-part-1-uy3333fr) by David Alecrim
- [Micro frontend tutorial: Creating a form with React + Module Federation](https://tsh.io/blog/micro-frontend-tutorial) by Robert Goik
- [Micro-Frontends: What, why, and how](https://levelup.gitconnected.com/micro-frontends-what-why-and-how-bf61f1f0a729) by Rany ElHousieny
- [You probably don't need a micro-frontend](https://blog.scottlogic.com/2021/02/17/probably-dont-need-microfrontends.html) by Colin Eberhardt
- [Serverless Micro-Frontends with the AWS CDK](https://dev.to/fllstck/serverless-micro-frontends-with-the-aws-cdk-3lf) by Fullstack Frontend

### 2020

- [Micro Frontends Pattern Comparison](https://dev.to/florianrappl/micro-frontends-pattern-comparison-1dh0) by Florian Rappl
- [How to build a micro-frontends architecture, with Angular and Webpack Module Federation](https://medium.com/agorapulse-stories/building-a-micro-frontends-architecture-in-2021-with-angular-and-webpack-module-federation-50d073617645) by Benoit Hediard
- [Micro frontends: my lessons learned](https://dev.to/playfulprogramming/micro-frontends-my-lessons-learned-1pcp) by Natalia Venditto
- [Webpack 5 and Module Federation - A Microfrontend Revolution](https://dev.to/marais/webpack-5-and-module-federation-4j1i) by Marais Rossouw
- [The Microfrontend Revolution – Part 2: Module Federation with Angular](https://www.angulararchitects.io/blog/the-microfrontend-revolution-part-2-module-federation-with-angular/) by Manfred Steyer
- [The Story of Micro Frontends](https://medium.com/@infoxicator/the-story-of-micro-frontends-e6cfa5752939) by Ruben Casas
- [Lessons from DAZN: Scaling Your Project with Micro-Frontends](https://www.infoq.com/presentations/dazn-microfrontend/) by Luca Mezzalira (InfoQ)
- [Building Micro Frontend with SSR — Routing](https://levelup.gitconnected.com/building-micro-frontend-with-ssr-part-2-routing-d86480de8894) by Vlad Fedosov
- [Getting Out of Version-Mismatch-Hell with Module Federation](https://www.angulararchitects.io/blog/getting-out-of-version-mismatch-hell-with-module-federation/) by Manfred Steyer
- [Microservices frontend: module federation, an handsome promise](https://medium.com/cdiscount-engineering/microservices-frontend-module-federation-an-handsome-promise-3b309944c215) by Julien Froidefond
- [Dynamic Module Federation with Angular](https://www.angulararchitects.io/blog/dynamic-module-federation-with-angular/) by Manfred Steyer
- ["Module Federation Light": Using Microfrontends With Angular Already Today](https://www.angulararchitects.io/blog/module-federation-light-using-microfrontends-with-angular-already-today/) by Manfred Steyer
- [The Microfrontend Revolution: Module Federation in Webpack 5](https://www.angulararchitects.io/blog/the-microfrontend-revolution-module-federation-in-webpack-5/) by Manfred Steyer
- [Webpack 5 Module Federation: A game-changer in JavaScript architecture](https://medium.com/swlh/webpack-5-module-federation-a-game-changer-to-javascript-architecture-bcdd30e02669) by Zack Jackson
- [Building Micro-Frontends With Single-spa, React, and Vue](https://dzone.com/articles/building-micro-frontends-with-single-spa-and-react) by Mayur Ingle
- [Story behind Micro Frontends in Sabre](https://medium.com/@elastofragmentoplast/story-behind-micro-frontends-in-sabre-9c776861433d) by Kamil Thomas
- [Thoughts About Micro-Frontends in 2020](https://medium.com/better-programming/thoughts-about-micro-frontends-in-2020-dd95eb7216f) by JS Dev Ray
- [Let's Build Micro Frontends with NextJS and Module Federation!](https://medium.com/the-hamato-yogi-chronichels/lets-build-micro-frontends-with-nextjs-and-module-federation-b48c2c916680) by Yoav Ganbar

### 2019

- [Micro-frontends decisions framework](https://medium.com/@lucamezzalira/micro-frontends-decisions-framework-ebcd22256513) by Luca Mezzalira
- [Micro Frontends](https://martinfowler.com/articles/micro-frontends.html) by Cam Jackson
- [Micro-frontends, the future of Frontend architectures](https://medium.com/@lucamezzalira/micro-frontends-the-future-of-frontend-architectures-5867ceded39a) by Luca Mezzalira
- [I don't understand micro-frontends](https://medium.com/@lucamezzalira/i-dont-understand-micro-frontends-88f7304799a9) by Luca Mezzalira
- [Micro-frontend Architecture: Dynamic import chunks from another Webpack bundle at runtime](https://itnext.io/micro-frontend-architecture-dynamic-import-chunks-from-another-webpack-bundle-at-runtime-1132d8cb6051) by Zack Jackson
- [Micro Frontend Architecture: Replacing a monolith from the inside out](https://dev.to/scriptedalchemy/micro-frontend-architecture-replacing-a-monolith-from-the-inside-out-3ali) by Zack Jackson
- [Microfrontends: The Benefits of Microservices for Client-Side Development](https://thenewstack.io/microfrontends-the-benefits-of-microservices-for-client-side-development/) — The New Stack
- [The Strengths and Benefits of Micro Frontends](https://www.toptal.com/front-end/micro-frontends-strengths-benefits) by Bob Myers
- [Modern Web Engineering & Micro Frontends](https://www.ivaylopavlov.com/modern-web-engineering-micro-frontends/) by Ivaylo Pavlov
- [It's About Cutting Your Domain, Not (First And Foremost) About Micro Frontends!](https://www.angulararchitects.io/blog/its-about-cutting-your-domain-not-first-and-foremost-about-micro-frontends/) by Manfred Steyer
- [Five Things to Consider Before Choosing Micro Frontends](https://rangle.io/blog/five-things-to-consider-before-choosing-micro-frontends/) — Rangle
- [Slaying the UI AngularJS Monolith Using Micro Frontends Architecture](https://medium.com/capital-one-tech/slaying-the-ui-angularjs-monolith-using-a-micro-frontend-architecture-f6c6332652d3) — Capital One Tech

### 2018 and earlier

- [Angular, React, Vue.js and Co. Peacefully United Thanks to Micro Apps and Web Components](https://www.angulararchitects.io/blog/angular-react-vue-js-and-co/) by Manfred Steyer
- [A Software Architect's Approach Towards Using Angular (And SPAs In General) For Microservices Aka Microfrontends](https://www.angulararchitects.io/blog/a-software-architects-approach-towards/) by Manfred Steyer
- [Experiences Using Micro Frontends at IKEA](https://www.infoq.com/news/2018/08/experiences-micro-frontends/) — InfoQ
- [Front-End Micro Services](https://engineering.zalando.com/posts/2018/12/front-end-micro-services.html) — Zalando Engineering
- [Let's build a Webshop out of Micro Frontends](https://senacor.blog/microfrontends/) — Senacor
- [Micro Frontends - How I Built An SPA With Angular And React?](https://ivanjov.com/blog/micro-frontends-how-i-built-a-spa-with-angular-and-react/) by Ivan Jovanovic
- [Our micro-front-end web architecture](http://coreysnyder.me/how-i-setup-micro-frontends-for-a-large-web-application/) by Corey Snyder
- [Managing Frontend in the Microservices Architecture](https://allegro.tech/2016/03/Managing-Frontend-in-the-microservices-architecture.html) — Allegro Tech
- [Modernizing Upwork with Micro Frontends](https://www.upwork.com/blog/2017/05/modernizing-upwork-micro-frontends/) — Upwork

<div align="right"><b><a href="#contents">↥ Back to top</a></b></div>

## Talks

- [State of the Art of AI Tools in Micro-Frontend Architectures](https://www.youtube.com/watch?v=2DciND0Ng4w) by Luca Mezzalira (GOTO 2025)
- [Micro Frontends, Five Years After](https://www.youtube.com/watch?v=2AstTd0AaY8) by Max Gallo (jsday 2025)
- [Micro Frontends Discovery](https://www.youtube.com/watch?v=piKByrn-UNM) (Micro Frontends Summit 2023)
- [Module Federation & SSR](https://www.youtube.com/watch?v=x63PIpqQME8) by Zack Jackson (Micro Frontends Conference 2023)
- [Micro-Frontends anti-patterns](https://www.youtube.com/watch?v=EvD-gFX6kN0) by Luca Mezzalira (Craft Conference 2022)
- [Building Micro-Frontends](https://www.youtube.com/watch?v=jzjCn1TJ2X4) by Luca Mezzalira and Lucas Dohmen (GOTO Book Club)
- [Module Federation: the Federated Applications Revolution](https://www.youtube.com/watch?v=RRRBJBVqbG0) by Zack Jackson (InfoQ)
- [Getting started with microfrontends](https://www.youtube.com/watch?v=RxVuiccZJU8) by Luca Mezzalira
- [Serverless for Frontends](https://www.youtube.com/watch?v=8yI3O8-ej5I) by Florian Rappl
- [Rethinking Auth for SPAs and Micro Frontends: Easy and Secure With Gateways](https://speakerdeck.com/manfredsteyer/rethinking-auth-for-spas-and-micro-frontends-easy-and-secure-with-gateways) by Manfred Steyer
- [Beyond Micro Frontends: Frontend Moduliths for the Enterprise](https://speakerdeck.com/manfredsteyer/beyond-micro-frontends-frontend-moduliths-for-the-enterprise-at-enterjs2022) by Manfred Steyer
- [More Than Micro Frontends: 3 Further Use Cases for Module Federation](https://speakerdeck.com/manfredsteyer/more-then-micro-frontends-3-further-use-cases-for-module-federation-at-dwx-2022) by Manfred Steyer
- [The Microfrontend Revolution: Module Federation with Angular](https://speakerdeck.com/manfredsteyer/the-microfrontend-revolution-module-federation-with-angular-at-angularair) by Manfred Steyer
- [6 Things You Should Know About MicroFrontends](https://speakerdeck.com/manfredsteyer/6-things-you-should-know-about-microfrontends-at-ngcopenhagen-juni-2020) by Manfred Steyer
- [Micro Frontend Architecture: Building an Extensible UI Platform](https://www.youtube.com/watch?v=9Xo-rGUq-6E) by Erik Grijzen (Devoxx)
- [Patterns for micro frontends](https://www.youtube.com/watch?v=A3n1n5QRmF0) by Erik Dörnenburg (code.talks 2019)
- [Micro frontends: extending service-oriented architecture to frontend development](https://www.youtube.com/watch?v=Il9O2vchlRg) by Jakub Sowiński (Devoxx)
- [Web Components & Micro Apps: Angular, React & Vue peacefully united?](https://www.youtube.com/watch?v=1KJQurclLdw) by Manfred Steyer (International JavaScript Conference)
- [Micro-frontend: a microservice architecture from your frontend web apps](https://slides.com/willmendesneto/micro-frontend-a-microservice-architecture-from-your-frontend-web-apps) by Wilson Mendes
- [Introduction to micro-frontends](https://conferences.oreilly.com/fluent/fl-ca/public/schedule/detail/64834) (O'Reilly Fluent)
- [Micro Frontends - Why do we need Micro Frontends](https://fr.slideshare.net/SrikanthJallapuram/micro-frontends-78813796) by Srikanth Jallapuram
- [A Micro Frontends Future: Using Angular with React and Vue in Enterprise apps](https://www.youtube.com/watch?v=yPniBH5sjA4) (ForwardJS)
- [Introduction to Micro Frontends](https://www.youtube.com/watch?v=LH3QoDWAD8k) (RSconf 2018)
- [Micro Frontends: Break Up Your Web App!](https://www.youtube.com/watch?v=o1Sr39DVdOQ) by Michael Geers
- [A High-Performance Solution to Microservices UI Composition](https://www.youtube.com/watch?v=E6_UyQPmiSg) by Arif Wider and Alexey Gravanov (NDC)
- [Break up with your Frontend Monolith](https://slides.com/elisabethengel/micro-frontends-extended) by Elisabeth Engel ([more slides](https://slides.com/elisabethengel/))
- [The Key to Scaling Single Page Applications, Micro Frontends](https://www.youtube.com/watch?v=ZkHp_qbaCok) — Rangle webinar
- 🇩🇪 [Micro-Frontends im REWE Shop: Evolution eines Headers](https://speakerdeck.com/drunknzombiecow/micro-frontends-im-rewe-shop-evolution-eines-headers-1) by Nils Röhrig

<div align="right"><b><a href="#contents">↥ Back to top</a></b></div>

## Books

- [Building Micro-Frontends, 2nd Edition](https://www.oreilly.com/library/view/building-micro-frontends-2nd/9781098170776/) by Luca Mezzalira (O'Reilly, 2025) — [companion website](https://www.buildingmicrofrontends.com/)
- [The Art of Micro Frontends, 2nd Edition](https://www.packtpub.com/en-us/product/the-art-of-micro-frontends-9781835460351) by Florian Rappl (Packt, 2024)
- [Micro Frontends in Action](https://www.manning.com/books/micro-frontends-in-action) by Michael Geers (Manning, 2020)
- [Enterprise Angular: Micro Frontends and Moduliths with Angular](https://leanpub.com/enterprise-angular) by Manfred Steyer (Leanpub)
- [Journey to Micro Frontends](https://leanpub.com/journeytomfe) by Brendon Co (Leanpub)
- [Software Architecture Patterns for Serverless Systems](https://www.packtpub.com/product/software-architecture-patterns-for-serverless-systems/9781800207035) by John Gilbert (Packt)
- [Micro Frontends Architecture: Introduction, Design, Techniques & Technology](https://www.amazon.de/Micro-Frontends-Architecture-Introduction-Techniques/dp/1097927989/) by Ajay Kumar
- [Micro Frontend & Micro Services](https://www.google.de/books/edition/Micro_Frontend_Micro_Services/pOvtDwAAQBAJ) by Muralikrishna T

<div align="right"><b><a href="#contents">↥ Back to top</a></b></div>

## Videos and courses

- [Micro Frontends Conference 2024](https://www.youtube.com/playlist?list=PLQ9i8GS-LNXk2uLpVXV484lk20FDKpnAX) — full playlist
- [Micro Frontends Conference 2023](https://www.youtube.com/playlist?list=PLQ9i8GS-LNXkJulBBvezBeOVeRJTF8TjY) — full playlist
- [Micro-Frontends Course – Beginner to Expert](https://www.youtube.com/watch?v=lKKsjpH09dU) — freeCodeCamp
- [Module Federation](https://www.youtube.com/playlist?list=PLNqp92_EXZBLr7p7hn6IYa1YPNs4yJ1t1) — video series by Jack Herrington
- [Professional Micro-Frontend Shared State Setup](https://www.youtube.com/watch?v=432thqUKs-Y) by Jack Herrington
- [Microfrontends and single-spa](https://www.youtube.com/playlist?list=PLLUD8RtHvsAOhtHnyGx57EYXoaNsxGrTU) — video series by Joel Denning
- [8 things you should know about microfrontends](https://www.youtube.com/watch?v=6-ni_4BS-JU) — interview with Florian Rappl (LogRocket)

<div align="right"><b><a href="#contents">↥ Back to top</a></b></div>

## Frameworks and libraries

### Module Federation and build tooling

- [Module Federation (core)](https://github.com/module-federation/core) — runtime, bundler plugins (webpack, Rspack) and type sharing for Module Federation 2.0.
- [@module-federation/vite](https://github.com/module-federation/vite) — official Module Federation plugin for Vite.
- [vite-plugin-federation](https://github.com/originjs/vite-plugin-federation) — Module Federation for Vite and Rollup.
- [Native Federation](https://www.npmjs.com/package/@softarc/native-federation) — bundler-agnostic federation on ES modules and import maps; also for [Angular](https://www.npmjs.com/package/@angular-architects/native-federation) and [vanilla JS](https://www.npmjs.com/package/vanilla-native-federation).
- [@angular-architects/module-federation](https://github.com/angular-architects/module-federation-plugin) — Module Federation and Native Federation tooling for the Angular CLI.
- [es-module-shims](https://github.com/guybedford/es-module-shims) — polyfill for import maps and other ES module features.
- [import-map-overrides](https://github.com/single-spa/import-map-overrides) — override import map entries in the browser for local development.

### Orchestrators and client-side frameworks

- [single-spa](https://single-spa.js.org/) — framework-agnostic router and lifecycle orchestrator for micro-frontends.
- [qiankun](https://github.com/umijs/qiankun) — single-spa based solution with sandboxing and style isolation.
- [Wujie](https://github.com/Tencent/wujie) — micro-frontend framework based on Web Components and iframes, by Tencent.
- [MicroApp](https://github.com/jd-opensource/micro-app) — Web Component based micro-frontend framework, by JD.
- [Garfish](https://github.com/web-infra-dev/garfish) — micro-frontend framework with JS sandboxing, by ByteDance.
- [icestark](https://github.com/ice-lab/icestark) — micro-frontend solution for large applications, by Alibaba.
- [Piral](https://piral.io/) — framework for modular portal applications built from "pilets".
- [Luigi](https://github.com/luigi-project/luigi) — enterprise micro-frontend framework (originally by SAP).
- [Web Fragments](https://web-fragments.dev/) — fragment-based micro-frontends with isolated JS contexts and gradual migration.
- [Feature Hub](https://feature-hub.io/) — create scalable web applications using micro-frontends, by SinnerSchrader.
- [micro-lc](https://github.com/micro-lc/micro-lc) — open-source micro-frontend orchestrator, by Mia-Platform.
- [ngx-planet](https://github.com/worktile/ngx-planet) — micro-frontend library for Angular.
- [Buffet](https://github.com/kadharmfn/buffet) — Next.js host that loads independently deployed React remotes at runtime, with shared state, SSO, routing and failure isolation.

### Server-side composition

- [Isomorphic Layout Composer (ILC)](https://github.com/namecheap/ilc) — micro-frontend composition into a SPA with SSR and i18n, by Namecheap.
- [OpenComponents](https://opencomponents.github.io/) — server- and client-side rendered micro-frontend components with a registry.
- [Podium](https://podium-lib.io/) — server-side composition of micro-frontends ("podlets") into layouts.
- [Vercel Microfrontends](https://github.com/vercel/microfrontends) — routing and local development tooling for microfrontends on Vercel.

### Legacy and unmaintained

These projects are archived or no longer actively maintained, but they are still useful as historical references.

- [Tailor](https://github.com/zalando/tailor) — streaming layout service for front-end microservices, by Zalando (archived).
- [One App](https://github.com/americanexpress/one-app) — modular application platform, by American Express (archived).
- [Misk-Web](https://cashapp.github.io/misk-web/) — TypeScript + React micro-frontend framework, by Cash App (archived).
- [Puzzle JS](https://github.com/puzzle-js/puzzle-js) — micro-frontend framework for scalable websites.
- [Ara Framework](https://ara-framework.github.io/website/) — micro-frontends with Airbnb Hypernova.
- [Microfronts](https://github.com/eavichay/microfronts) — polyglot front-end solution for running multiple frameworks as one.
- [Mooa](https://github.com/phodal/mooa) — independent-deployment micro-frontend framework for Angular, based on single-spa.
- [Scalecube-js](https://github.com/scalecube/scalecube-js) — toolkit for microservice and micro-frontend architectures.
- [RollCake SPA](https://github.com/rollcakejs/rollcake-spa) — incrementally adoptable framework for building micro-frontends.
- [Nut JS](https://nut.js.org) — a framework built for micro-frontends.

<div align="right"><b><a href="#contents">↥ Back to top</a></b></div>

## Research papers

Peer-reviewed publications, newest first. Open-access preprints are linked where available; non-peer-reviewed work is listed separately under [Preprints](#preprints).

### 2026

- [Micro Frontends in the wild: A field study of architectural problems, associated factors, and consequences](https://doi.org/10.1016/j.jss.2026.113189) — Silva et al., *Journal of Systems and Software*
- [How Do Developers Adopt Micro-Frontends? A Survey on Drivers and Challenges](https://doi.org/10.1109/compsac69091.2026.00081) — Lemos and Cavalcante, *COMPSAC 2026*
- [Five Years of Microfrontends at Kiavi](https://doi.org/10.1109/icsa-c68850.2026.00022) — Keeling, *ICSA 2026 Companion*
- [Teaching Micro Frontends: Insights from Two Controlled Experiments on Guidelines and Anti-patterns](https://doi.org/10.5753/jserd.2026.7762) — Silva, Rodrigues and Conte, *Journal of Software Engineering Research and Development*
- [MIAPI: Micro Frontends Inspection Method for Anti-pattern Identification](https://doi.org/10.5753/sbqs.2026.32621) — Santos, Silva and Conte, *SBQS 2026*
- [Micro Frontends: Definition, Classifications, Challenges, Implementation Approaches and Communication Methods](https://doi.org/10.5753/sbes.2026.25412) — Castro and Lucrédio, *SBES 2026*
- [An Empirical Study of Heterogeneous Microfrontends Across Development and Production Environments](https://doi.org/10.1109/meco70748.2026.11579173) — Budakova et al., *MECO 2026*
- [Microfrontends versus Monolithic Frontends: An Experimental Study on Performance in Web Applications](https://doi.org/10.1109/jiot.2026.3731417) — Dos Santos et al., *IEEE Internet of Things Journal*
- [Scaling Secure Fintech Applications With Micro Frontends: A Case Study in Regulated Environments](https://doi.org/10.1109/access.2025.3638252) — Fedytskyi, *IEEE Access*
- [Framework-aware query orchestration for Angular micro-frontends: a type-safe approach to GraphQL deduplication and performance optimization](https://doi.org/10.7717/peerj-cs.3650) — Balasubramanian, *PeerJ Computer Science*
- [Microfrontend: A Survey on Industry Practices](https://doi.org/10.5220/0013968200004018) — dos Santos et al., *ICEIS 2026*
- [Micro-Frontend Architecture: A Qualitative Study of Practical Implementations](https://doi.org/10.1007/978-3-032-24513-7_14) — Puka et al., *CCIS (Springer)*
- [A Reference Model to Support the Development of Micro Frontend Applications Based on Server-Driven User Interface](https://doi.org/10.1007/978-3-032-32023-0_47) — de Moraes, de Almeida and Affonso, *WorldCIST 2026 (LNNS)*
- [Balancing Consistency and Independency in Micro-Frontend State Management Architecture](https://doi.org/10.1109/miucc70118.2026.11794647) — Mira et al., *MIUCC 2026*

### 2025

- [A Catalog of Micro Frontends Anti-Patterns](https://doi.org/10.1109/icse55347.2025.00079) — da Silva, Rodrigues and Conte, *ICSE 2025* ([preprint](https://arxiv.org/html/2411.19472v1))
- [Toward Bundler-Independent Module Federations: Enabling Typed Micro-Frontend Architectures](https://doi.org/10.1109/icsa-c65153.2025.00013) — Lando and Hasselbring, *ICSA 2025 Companion* ([preprint](https://arxiv.org/html/2501.18225v1))
- [Exploring Micro Frontends: A Case Study Application in E-Commerce](https://doi.org/10.1007/978-3-032-04403-7_17) — Kojo et al., *ECSA 2025 Tracks and Workshops (LNCS)* ([preprint](https://arxiv.org/abs/2506.21297))
- [Micro-Frontend Architecture in Software Development: A Systematic Mapping Study](https://doi.org/10.5220/0013195800003929) — Cunha de Amorim and Canedo, *ICEIS 2025*
- [Evaluating Strategies for Teaching Micro Frontends: Do Anti-patterns Help?](https://doi.org/10.5753/sbes.2025.11029) — Silva, Rodrigues and Conte, *SBES 2025*
- [Micro Frontend Architecture for Robotic Systems: a Systematic Approach With Design Rationale](https://doi.org/10.1109/rose66716.2025.00005) — Silva et al., *RoSE 2025*
- [Guidelines for Adoption Micro-frontend Architecture](https://doi.org/10.5753/sbsi.2025.246619) — Amorim et al., *SBSI 2025*
- [Frontend Development: A Comparative Evaluation of Monolithic, Micro-Frontends, and Multi-Standalone Architectures](https://doi.org/10.1109/commantel68363.2025.11368608) — Zafeiropoulos et al., *ComManTel 2025*
- [Micro-Frontend Architecture: A Comparative Study of Startups and Large Established Companies – Suitability, Benefits, Challenges, and Practical Insights](https://doi.org/10.1109/SCSE65633.2025.11030972) — Sutharsica and Arambepola, *SCSE 2025*
- [Maintainability improvement of microservices based applications using micro frontend](https://doi.org/10.1080/1206212X.2025.2450250) — Kaushik et al., *International Journal of Computers and Applications*

### 2024

- [Micro Frontend-Based Development: Concepts, Motivations, Implementation Principles, and an Experience Report](https://doi.org/10.5220/0012627300003690) — Moraes et al., *ICEIS 2024*
- [Investigating Benefits and Limitations of Migrating to a Micro-Frontends Architecture](https://doi.org/10.5753/sbes.2024.3303) — Antunes et al., *SBES 2024* ([preprint](https://arxiv.org/abs/2407.15829))
- [Microfront-End: Systematic Mapping](https://doi.org/10.5220/0013015400003825) — dos Santos et al., *WEBIST 2024*
- [A New Integration Approach to support the Development of Build-time Micro Frontend Architecture Applications](https://doi.org/10.5753/sbes.2024.3585) — Moraes and Affonso, *SBES 2024*
- [Assessing the feasibility of Micro frontend architecture in native mobile app development](https://doi.org/10.1145/3691620.3695313) — Capdepon et al., *ASE 2024*
- [Facilitating End-User Development of Websites with Micro-Frontends](https://doi.org/10.1007/978-3-031-78093-6_18) — Haas et al., *ICWE 2024 (LNCS)*
- [Micro Frontend Application Shell and Module Federation Architecture Implementation and Comparison](https://doi.org/10.1109/icodse63307.2024.10829917) — Bahiense-Junior et al., *ICoDSE 2024*
- [Dynamic Micro-Frontends](https://doi.org/10.1109/icetran62308.2024.10645144) — Kičić et al., *IcETRAN 2024*
- [Challenges, Communication and Future of Micro Frontends Development and Implementation](https://doi.org/10.1109/dessert65323.2024.11122150) — Stepanov and Klym, *DESSERT 2024*
- [Implementing Digital Twins via micro-frontends, micro-services, and web 3D](https://doi.org/10.1016/j.cag.2024.103946) — Simões et al., *Computers & Graphics*
- [Micro Frontend Based Performance Improvement and Prediction for Microservices Using Machine Learning](https://link.springer.com/article/10.1007/s10723-024-09760-8) — Kaushik et al., *Journal of Grid Computing*
- [The advantages of Micro-Frontend architecture for developing web application](https://ieeexplore.ieee.org/abstract/document/10577836) — Gashi et al., *MECO 2024*
- [State Management Techniques and Options for Microfrontend Web Development](https://www.internationaljournalssrg.org/IJCSE/2024/Volume11-Issue7/IJCSE-V11I7P102.pdf) — Gaur, *SSRG IJCSE*
- [Applications of Micro-Frontend Application Development in a Customer Support CRM](https://doi.org/10.14445/22312803/ijctt-v72i6p103) — Gaur, *IJCTT*

### 2023

- [TwinArk: A Unified Framework for Digital Twins based on Micro-frontends, Micro-Services, and Web 3D](https://doi.org/10.1145/3611314.3615915) — Simões et al., *Web3D 2023*
- [Experiences on a Frameworkless Micro-Frontend Architecture in a Small Organization](https://ieeexplore.ieee.org/abstract/document/10092645) — Männistö et al., *ICSA 2023 Companion*
- [An Approach to Follow Microservices Principles in Frontend](https://doi.org/10.1109/AICT59525.2023.10313208) — Perlin et al., *AICT 2023*
- [Evaluating Micro Frontend Approaches for Code Reusability](https://link.springer.com/chapter/10.1007/978-3-031-22792-9_8) — Stefanovska and Trajkovik, *ICT Innovations 2022 (CCIS)*
- [The Future of Web Development: An In-depth Analysis of Micro-Frontend Approaches](https://www.researchgate.net/publication/376477757_The_Future_of_Web_Development_An_In-depth_Analysis_of_Micro-Frontend_Approaches) — Savani
- [State Management in Micro Frontends: Challenges and Strategies](https://www.researchgate.net/publication/375888229_State_Management_in_Micro_Frontends_Challenges_and_Strategies) — Savani

### 2022 and earlier

- [Micro-Frontends: Principles, Implementations, and Pitfalls](https://doi.org/10.1145/3561846.3561853) — Taibi and Mezzalira, *ACM SIGSOFT Software Engineering Notes* (2022)
- [Implementing Micro Frontends Using Signal-based Web Components](https://doi.org/10.2197/ipsjjip.30.505) — Nishizu and Kamina, *Journal of Information Processing* (2022)
- [Motivations, Benefits, and Issues for Adopting Micro-Frontends: A Multivocal Literature Review](https://doi.org/10.1016/j.infsof.2021.106571) — Peltonen, Mezzalira and Taibi, *Information and Software Technology* (2021) ([preprint](https://arxiv.org/abs/2007.00293))
- [Enterprise-Level Migration to Micro Frontends in a Multi-Vendor Environment](https://doi.org/10.12700/aph.18.8.2021.8.1) — Pölöskei and Bub, *Acta Polytechnica Hungarica* (2021)
- [MicroFrontends as Opportunity for Process Orchestration Layer Architecture in Modular Process Plants](https://doi.org/10.1109/etfa45728.2021.9613474) — Lorenz et al., *ETFA 2021*
- [A Brief Review of Micro-frontends](https://uijrt.com/articles/v2/i8/UIJRTV2I80017.pdf) — Prajwal et al. (2021)
- [Micro-frontends: application of microservices to web front-ends](https://doi.org/10.22667/JISIS.2020.05.31.049) — Pavlenko et al., *JISIS* (2020)
- [A Novel Application of Educational Management Information System based on Micro Frontends](https://www.sciencedirect.com/science/article/pii/S1877050920320688) — Wang et al., *Procedia Computer Science* (2020)
- [Towards a Modular Architecture for Industrial HMIs](https://ieeexplore.ieee.org/document/9212011) — Shakil and Zoitl, *ETFA 2020*
- [Research and Application of Micro Frontends](https://iopscience.iop.org/article/10.1088/1757-899X/490/6/062082/pdf) — Yang et al., *IOP Conf. Series: Materials Science and Engineering* (2019)
- [Patent: Customer service representative dashboard application (micro-frontend CRM)](https://patents.google.com/patent/US20200226615A1/en) — Gaur et al.

### Preprints

Not (yet) peer-reviewed.

- [Where should micro frontends be composed? An empirical comparison of Module Federation, Single-SPA and React Server Components](https://doi.org/10.5281/zenodo.23541919) — Kumar, Zenodo (2026)
- [Migrating Web Applications to Micro-Frontends: An Exploratory Survey of Strategies, Practices, and Impacts](https://doi.org/10.5281/zenodo.21614164) — Lemos, Cavalcante and Batista, Zenodo (2026)
- [Micro-Frontend Architectures for Modern User Interfaces in Enterprise Systems: A Systematic Mapping Study](https://ssrn.com/abstract=5312102) — Marco and Farias, SSRN (2025)
- [Exploring the technologies and architectures used to develop micro-frontend applications: A systematic mapping and emerging perspectives](http://dx.doi.org/10.13140/RG.2.2.21968.52481) — Marco and Farias (2024)

<div align="right"><b><a href="#contents">↥ Back to top</a></b></div>

## Theses

- [Benefits and Challenges of Microfrontends in Large-Scale Frontend Systems: A Systematic Literature Review](https://www.utupub.fi/bitstreams/0b2fa99f-7fac-4b0e-8738-09310fdcdfb8/download) — H. Yohannes, University of Turku (2026)
- [Micro-frontend interoperability: a design for test automation in continuous integration](http://hdl.handle.net/10138/634312) — L. Halttunen, University of Helsinki (2026)
- [A Catalog of Micro Frontends Anti-patterns](https://tede.ufam.edu.br/handle/tede/11002) — N. P. S. da Silva, Federal University of Amazonas (2025)
- [Microfrontends in Practice: Adoption Challenges and Architectural Trade-Offs](https://odr.chalmers.se/items/40928b77-5878-48f6-afe9-861fe30d6ac6) — P. S. Sokhan and A. Wickström Johansson, Chalmers / University of Gothenburg (2025)
- [Comparative Evaluation of Micro Frontend Architectures for Cross-Framework Applications](http://hdl.handle.net/10138/598196) — Fan, University of Helsinki (2025)
- [Suitability of Micro-Frontends for an AI as a Service Platform](https://reposit.haw-hamburg.de/handle/20.500.12738/14575) — T. Kübra, HAW Hamburg (2024)
- [Micro-Frontends Integration Strategies: Breaking Boundaries](https://www.theseus.fi/handle/10024/855672) — O. Al-Mashhadani (2024)
- [Scaling a Software Platform Using Micro Frontend](https://www.theseus.fi/bitstream/handle/10024/799668/Thesis_final.pdf) — K. Zateishchikov (2023)
- [Managing Micro Frontends Across Multiple Tech Stacks - Sharing, Finding & Publishing](https://lup.lub.lu.se/student-papers/record/9128849) — A. Simeunovic and U. Tripunovic, Lund University (2023)
- [Moderation panel for the virtual event platform as a micro frontend module](https://www.theseus.fi/handle/10024/754390) — S. Azizyan (2022)
- [The Migration of a Large-Scale Web Application from Monolith to Micro-frontends](https://aaltodoc.aalto.fi/handle/123456789/116357) — Z. Xiao, Aalto University (2022)
- 🇩🇪 [Extrahieren von Micro-Frontends aus einer monolithischen Frontend-Anwendung](https://www.szi.uni-bremen.de/wp-content/uploads/2022/04/thesis-lando-2022.pdf) — B. Lando, University of Bremen (2022)
- [Design Systems for Micro Frontends: An Investigation into the Development of Framework-Agnostic Design Systems using Svelte and Tailwind CSS](https://epb.bibl.th-koeln.de/frontdoor/index/index/docId/1666) — M. C. Klimm, TH Köln (2021)
- [Micro frontend architecture for cross framework reusability in practice](https://libstore.ugent.be/fulltxt/RUG01/002/946/106/RUG01-002946106_2021_0001_AC.pdf) — Ghent University (2021)
- [An Exploratory Study of Micro Frontends](https://www.diva-portal.org/smash/get/diva2:1570726/FULLTEXT01.pdf) — A. Montelius, Linköping University (2021)
- [From Backend to Frontend: Case study on adopting Micro Frontends from a Single Page ERP Application monolith](https://doi.org/10.34726/hss.2021.85306) — M. Kroiß, TU Wien (2021)
- [Plutt: A tool for creating type-safe and version-safe microfrontends](https://www.diva-portal.org/smash/get/diva2:1463748/FULLTEXT01.pdf) — J. Celik, KTH (2020)
- 🇩🇪 [Microservices-Architekturen für Webanwendungen: Micro-Frontends](https://bit.ly/3eHQ0ss) — B. Lando (2019)
- 🇩🇪 [Micro-Frontends](<https://orix.ost.ch/id/eprint/733/1/HS%202018%202019-SA-EP-Baumann-Micro-Frontends%20(Themenbereich%20Microservices%20DevOps).pdf>) — M. Baumann, OST (2019)

<div align="right"><b><a href="#contents">↥ Back to top</a></b></div>

## Examples and proofs of concept

- [module-federation-examples](https://github.com/module-federation/module-federation-examples) — implementation examples by the creators of Module Federation.
- [single-spa-examples](https://github.com/single-spa/single-spa-examples) — example applications for single-spa.
- [neuland/micro-frontends](https://github.com/neuland/micro-frontends) — source code of the examples from micro-frontends.org.
- [Nx examples](https://github.com/nrwl/nx-examples) — example Nx workspace.
- [bimf](https://github.com/cau-se/bimf) — bundler-independent micro-frontends demo with Rspack and Module Federation 2.0.
- [angular-react-microfrontend](https://github.com/billyjov/angular-react-microfrontend) — Angular + React + Node.js + MySQL.

<div align="right"><b><a href="#contents">↥ Back to top</a></b></div>

## Community

### Stack Overflow

- [Micro frontend architecture advice](https://stackoverflow.com/q/47922293/)
- [Micro frontend application](https://stackoverflow.com/q/51297086/)
- [How to embed an Angular app into another app?](https://stackoverflow.com/q/52604189/)
- [Vue.js micro-frontend approach](https://stackoverflow.com/q/49196653/)

### X (Twitter) threads

- [Micro frontends can be managed in multiple repos or in a monorepo](https://x.com/ManfredSteyer/status/1290629421016195077) by Manfred Steyer
- [I don't understand micro frontends](https://x.com/dan_abramov/status/1132493678730252288) by Dan Abramov
- [Micro frontends and monorepos](https://x.com/victorsavkin/status/1259580635536072704) by Victor Savkin

<div align="right"><b><a href="#contents">↥ Back to top</a></b></div>

## Other lists

- [Awesome micro frontends](https://github.com/rajasegar/awesome-micro-frontends)

## Contributing

Contributions are welcome. Please open a pull request and:

- add the resource to the matching section (articles go under their publication year, newest first);
- use the format `[Title](URL) by Author` and, for papers, `[Title](DOI link) — Authors, *Venue*`;
- prefer stable links (DOIs, official docs, author-owned blogs) over mirrors or shortened URLs;
- mark non-English resources with a flag, e.g. 🇩🇪.

The [link checker](.github/workflows/check-links.yml) runs on every pull request that touches this file and once a week. It opens an issue when links break.
