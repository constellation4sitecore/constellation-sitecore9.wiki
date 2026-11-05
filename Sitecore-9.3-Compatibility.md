*Published 2020-07-28.*

Constellation NuGet packages have now been updated to support Sitecore 9.3. Look at the Version numbers when installing Constellation packages into your solution. Version 9.3.x is compatible with Sitecore 9.3.0 (initial release).

Sitecore 9.3 introduced breaking changes to *LinkManager*, *LinkProvider*, and *LinkOptions.* Because of this, Constellation version 9.1.x is not forward compatible with Sitecore 9.3 The following libraries must be updated:

-   [Constellation.Foundation.Linking](Foundation-Linking)
-   [Constellation.Foundation.Data](Foundation-Data)
-   [Constellation.Foundation.ModelMapping](Foundation-ModelMapping)
-   [Constellation.Foundation.Mvc\*](Foundation-Mvc)
-   [Constellation.Foundation.SitemapXml](Foundation-Sitemap-Xml)
-   Any [Feature](Feature-Components) level libraries you are using.

The Constellation API has not changed. The goal of Constellation is to provide you with Sitecore syntax candy – best practices and simplified coding for working with the Sitecore API *without changing the way Sitecore works*. Because of this, Sitecore’s changes to LinkManager should be invisible to your developers. Your existing Constellation-compatible code should work flawlessly once you update the NuGet packages.

Constellation has dozens of successful implementations on Sitecore 9.1.1.  
[https://www.notimpossible.com/](https://www.notimpossible.com/) is a small example: [Verndale](https://www.verndale.com) actually built this site twice in a span of three months with radically different designs.

We look forward to keeping Constellation active in version 9.3 and beyond.

-   Check out [the source code](https://github.com/constellation4sitecore/constellation-sitecore9/tree/9-3)
-   Check out the [NuGet packages](https://www.nuget.org/packages?q=sitecorerick+constellation.foundation)
-   Read [the Manuals](All-Components)

---
*Originally published at constellation4sitecore.com/2020/07/28/sitecore-9-3-compatibility/*
