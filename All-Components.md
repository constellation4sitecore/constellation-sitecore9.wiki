Constellation follows Sitecore’s Helix guidelines. Each Library is modular and if it has dependencies, the dependencies are only upstream from the Helix layer of the Library.

[See Foundation Level Components](Foundation-Components)

[See Feature Level Components](Feature-Components)

## Components Organized by Purpose

### Infrastructure Improvements

These components either provide superior facades to Sitecore features or improve them with additional functionality.

-   [Constellation.Foundation.Caching](Foundation-Caching)
-   [Constellation.Foundation.Contexts](Foundation-Contexts)

### Developer Quality of Life

These components have Extension methods to common Sitecore objects that make them easier to use, or clarify the context of their use.

-   [Constellation.Foundation.Data](Foundation-Data)
-   [Constellation.Foundation.Globalization](Foundation-Globalization)

These components radically simplify the task of developing Renderings in Sitecore.

-   [Constellation.Foundation.Mvc](Foundation-Mvc)
-   [Constellation.Foundation.ModelMapping](Foundation-ModelMapping)

### Utility Components

These components are standalone modules that perform discrete tasks. If they are Foundation -level they are meant to be extended.

-   [Constellation.Foundation.PackageVerification](Foundation-Package-Verification)
-   [Constellation.Foundation.SitemapXml](Foundation-Sitemap-Xml)
-   [Constellation.Feature.ItemSorting](Feature-Item-Sorting)
-   [Constellation.Feature.UrlFriendlyPageNames](Feature-URL-Friendly-Page-Names)

### Opinionated Information Architecture Components

These components require specific Sitecore information architecture to work. The required “starter” Templates are provided, and need to be intergrated into your Project-level components to be used successfully. If installed into an existing Sitecore solution, some Information Architecture changes may be necessary.

-   [Constellation.Feature.Navigation](Feature-Navigation)
-   [Constellation.Feature.PageAnalyticsScripts](Feature-Page-Analytics-Scripts)
-   [Constellation.Feature.PageTagging](Feature-Page-Tagging)

### Deprecated Components

These components have been replaced with other Constellation modules and are maintained here only for posterity.

-   Constellation.Foundation.Items
-   Constellation.Feature.SitemapXml

---
*Originally published at constellation4sitecore.com/all-components/*
