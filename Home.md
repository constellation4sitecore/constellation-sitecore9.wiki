# Constellation, a series of Libraries that enhance your Sitecore development experience.

Constellation follows Sitecore's Helix guidelines. Each Library is modular and if it has dependencies, the dependencies are only upstream from the Helix layer of the Library.

# Components by Helix Layer

## Foundation Layer Components
* Constellation.Foundation.Caching
* Constellation.Foundation.Contexts
* Constellation.Foundation.Data
* Constellation.Foundation.Datasources
* Constellation.Foundation.Globalization
* Constellation.Foundation.Items
* [Constellation.Foundation.ModelMapping](ModelMapping)
* Constellation.Foundation.Mvc
* Constellation.Foundation.PackageVerification
* Constellation.Foundatoin.SitemapXml

## Feature Layer Components
* Constellation.Feature.ItemSorting
* Constellation.Feature.Navigation
* Constellation.Feature.PageAnalyticsScripts
* Constellation.Feature.PageTagging
* Constellation.Feature.UrlFriendlyPageNames

# Components Organized by Purpose
## Infrastructure Improvements
These components either provide superior facades to Sitecore features or
improve them with additional functionality.
* Constellation.Foundation.Caching
* Constellation.Foundation.Contexts

## Developer Quality of Life
These components have Extension methods to common Sitecore objects that
make them easier to use, or clarify the context of their use.
* Constellation.Foundation.Data
* Constellation.Foundation.Globalization
These components radically simplify the task of developing Renderings
in Sitecore.
* Constellation.Foundation.Mvc
* [Constellation.Foundation.ModelMapping](ModelMapping)

## Utility Components
These components are standalone modules that perform discrete tasks. If they are Foundation
-level they are meant to be extended.
* Constellation.Foundation.PackageVerification
* Constellation.Foundation.SitemapXml
* Constellation.Feature.ItemSorting
* Constellation.Feature.UrlFriendlyPageNames

## Opinionated Information Architecture Components
These components require specific Sitecore information architecture to work. The required "starter" Templates are provided, and need to be intergrated into your Project-level components to be used successfully. If installed into
an existing Sitecore solution, some Information Architecture changes may be necessary.
* Constellation.Feature.Navigation
* Constellation.Feature.PageAnalyticsScripts
* Constellation.Feature.PageTagging

## Deprecated Components
These components have been replaced with other Constellation modules and are maintained here only for posterity.
* Constellation.Foundation.Items
* Constellation.Feature.SitemapXml