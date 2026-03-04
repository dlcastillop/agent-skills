---
title: Getting Started
description: Learn how to get started with seo-in-astro.
---

Learn how to get started with `seo-in-astro`.

## Prerequisites

You will need to have an Astro website set up. If you don't have one yet, you can follow the ["Install Astro"](https://docs.astro.build/en/install-and-setup/) guide in the Astro docs to create one.

Additionally, your Astro website must meet the following requirements:

- **Astro 4.14.0 or higher**

**Note:** This library requires a paid license. [Learn more about pricing](https://seo-in-astro.dlcastillop.com/#pricing).

## Installation

1. Download the library `.tgz` file from [Ko-fi](https://ko-fi.com/s/bab3e7603e) if you purchased SEO in Astro, or from [this link](https://ko-fi.com/s/816f3ed7c5) if you purchased SEO Bundle.
   **Note:** If you purchased SEO in Astro or the SEO Bundle through other platforms, you can download it
   there instead of on Ko-fi.

2. Place the `.tgz` file in the root of your project and add it to your `package.json`:

   ```diff lang="json"
   // package.json
   {
     "dependencies": {
   +    "@dlcastillop/seo-in-astro": "file:./dlcastillop-seo-in-astro-1.0.0.tgz"
     }
   }
   ```

   Then install the dependencies:

   ```sh
   npm install
   ```

   ```sh
   yarn
   ```

   ```sh
   pnpm install
   ```

3. Configure the integration in your Astro configuration in the `astro.config.mjs` file.

   ```diff lang="js"
   // astro.config.mjs
   import { defineConfig } from 'astro/config'
   +import { seoInAstro } from "@dlcastillop/seo-in-astro";

    export default defineConfig({
      integrations: [
   +     seoInAstro({
   +       baseUrl: "https://example.com",
   +       siteName: "Example",
   +     }),
      ],
    });
   ```

4. You're all set! Start using the integration in your Astro project.

**Note:** Remember to track the library's `.tgz` file in your version control system to ensure it's available for deployment.