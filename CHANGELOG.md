# Change Log

All notable changes to the **GraphLens™** extension will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).


## [0.4.3] - 2026-12-22

### Multi-route & router-outlet support, Command Palette enhancements, and Winter Holiday Atmosphere 🎄❄️✨

### Features

#### Routing & Model
-   Added support for multiple routes for lazy-loaded modules and routed components
-   Introduced the `RouterOutlet` entity type with basic component association
-   Added support for multiple `router-outlet` instances across routing and routed entities

#### Command Palette & Relations List
-   Added a top `Source files` group for the current entity in the Relations list, with optional line numbers when multiple entities share a file
-   Added `router-outlet` entries for routes, components, and additional named outlets for modules, with direct navigation to their HTML templates
-   Added a `Show on Graph` action button to the Relations list header for the current entity
-   Added `Alt + RightArrow` shortcut support for drill-down commands (`Find Entity` and `Explore Relations`) in the Command Palette
-   Refined the contents and ordering of related entity groups

#### Winter Holiday Atmosphere
-   Introduced the Winter Holiday Atmosphere in GraphView, featuring garlands, an optional Snow toggle with `prefers-reduced-motion` accessibility support, festive loader decorations, and Santa hats on root nodes
-   Replaced the temporary Halloween setting with a permanent `graphlens.holidayAtmosphere` setting to control the seasonal decoration toggle in GraphView during holiday periods

### Core & Stability
-   Implemented outdated-format detection and notifications across Structure Tree, Command Palette lists, and GraphView, offering one-click workspace re-exploration and reopening of GraphView if needed
-   Increased maximum entity reference resolution attempts from 50 to 100 to further improve initial exploration reliability
-   Implemented deferred command dispatching during GraphView initialization, eliminating lag and dropped node-focus commands when invoked from the editor while GraphView is closed

### Improvements & Fixes
-   Refined tooltip movement animations in GraphView for faster, smoother transitions without spring bounce
-   Hid project refresh and workspace restart actions in the Structure Tree while an exploration is actively running
-   Fixed lazy-loading flag detection for routes loading payloads via default exports
-   Fixed route file path visibility toggling in the Relations list
-   Fixed and improved handling of `AppConfig` and the virtual `root` route entity in the Relations list

### Documentation
-   Added a new entry (#5) to section [6. FAQ](https://github.com/GraphLens/graphlens#6-faq) in `README.md`, explaining definition and reference lookup exceptions during initial full exploration and how to resolve them
-   Centered the final tagline in `README.md`


## [0.4.2] - 2026-11-11

### Core & Stability
-   Increased maximum entity reference resolution attempts from 20 to 50, enhancing initial exploration reliability during cold TypeScript Language Server start

### Relations & Entity Insights
-   Refined and optimized related entity groups for improved semantic clarity for the entities:
    -   Directives: added `Exported from` and elevated `Host directives` above connection groups
    -   Pipes: added `Exported from` group

### UI/UX Improvements
-   Added cursor pass-through for seasonal SVG overlays (spiderwebs and spiders) to prevent interfering with graph node interactions

### Documentation
-   Updated section [2.1. How It Works](https://github.com/GraphLens/graphlens#21-how-it-works) in `README.md`: refined project key features, clarified zero-configuration and core capabilities
-   Refined header badges for improved clarity and readability of project status, release timeline and metrics


## [0.4.1] - 2026-10-30

### Stability improvements and Halloween atmosphere 🎃🍬

### Features
-   Added settings to control visibility, alignment, and priority for the GraphLens status bar item
-   Implemented and improved a stateful tracking system for project-level notifications, such as missing entry points or configurations, that persists across single-project refreshes, but resets upon full workspace re-exploration
-   Introduced opt-in seasonal decorations in the GraphView panel, featuring corner spiderweb overlays, pumpkins on root graph nodes, and thematic loader animations, accessible via the `halloweenAtmosphere` setting and GraphView's General info

### Performance & Stability
-   Optimized the core BFS exploration algorithm
-   Refactored and stabilized the root-connection resolution algorithm for the Component Tree graph
-   Fixed and improved the processing of identical payloads for route entities

### UX/UI Enhancements
-   Refined and aligned icons for commands in the Command palette to improve readability and visual consistency
-   Implemented sorting of parent and child template units in the Relations list based on connection type priority
-   Added a warning notification when navigating to an entity whose highlight range falls outside modified file boundaries
-   Added icons, tooltips, and media query for the top navigation buttons at viewports below 770px in the GraphView
-   Preserved the bottom border of the top navigation when the exploration loader is visible
-   Improved graph ergonomics by auto-clearing multi-node selections when a new single node is clicked
-   Added a primary `Release Notes` action button to the update notification alongside community poll links


## [0.4.0] - 2026-10-04

### 🔭 Clear Aperture Release

### New Features & Extended Support

#### Exploration & Caching
-   Improved the UX and navigation flow of the exploration **Command Palette**, opened via the new command `"graphlens.openCommandPalette"`
-   Implemented two workspace exploration strategies – `"Use cache"` and `"Explore always"`, allowing faster initial startup by reusing indexed project metadata
-   Enabled the `"Use cache"` strategy by default for faster startup times; a one-time full exploration via `Restart exploration` may be required to migrate existing workspaces to the v0.4.0 schema

#### Related Entities & Structure Tree
-   Introduced the **Relations list** — a dedicated environment to explore connected Angular entities and groups, accessible via the Command Palette and new command `"graphlens.exploreRelations"`
-   Implemented consumer and template scopes for the Component tree entities
-   Renamed the sidebar Tree view to **Structure Tree** and updated its context menu actions

#### Host Directives & Pipes Support
-   Added support for the Directive Composition API via `hostDirectives` property
-   Added initial support for Pipes, currently without visual representation in the Structure Tree and graphs

#### Technology Support
-   Added support for spread operators, direct identifier assignments, and shorthand properties in decorator metadata
-   Improved entity type classification and added validation of cross-entity relationships
-   Added support for in-tag comments introduced in Angular v22
-   Added support for Angular Router and Angular Material external declarations

### UX/UI Enhancements

#### GraphView
-   Renamed the Webview panel to **GraphView**, accessible via the new command `"graphlens.openGraphView"`
-   Performed major UI redesign and refresh across graphs, increased min zoom, node and context menus with submenus, controls, toolbars, tooltips, and notifications
-   Consolidated the Graph Settings into a unified toolbar menu combining layers, connections, layout, flow, and graph algorithm settings
-   Added configuration to toggle and pause node connection animations for visual clarity and rendering performance

#### Navigation & Interaction
-   Added custom source-code highlighting with adjustable fade-out duration when navigating to entity definitions
-   Introduced configurable node link activation modes within GraphView

#### Notifications & Status Bar
-   Streamlined notification toasts by limiting verbosity and removing redundant confirmation buttons
-   Introduced GraphView notifications as a migration from editor-based notification system
-   Added exploration total duration in seconds and minutes (for scans exceeding 60s), and hover tooltip with last exploration date-time
-   Added a visual indicator `[cache]` when workspace data is restored from cache
-   Added explicit visual indicators for stopped and error states

### Performance & Stability
-   Renamed commands and extension context keys with full backward compatibility
-   Enhanced reference processing and soft in-class relationship detection
-   Optimized source code parsing and internal property lookup within hot paths
-   Optimized layout calculations and applied internal stability fixes for graph construction

### Documentation
-   Streamlined localization catalogs to ensure consistency and clarity
-   Refined documentation for better clarity on project goals

### Legal & Licensing
-   Updated EULA to [version 1.4](./LICENSE.txt):
    -   Explicitly included generated **lists** in the user-owned visual and analytical output (alongside graphs, tree views, and visualizations)
    -   Strengthened IP protections prohibiting automated scraping, internal model extraction, and utilizing AI agents or ML training for competitive reverse engineering


## [0.3.5] - 2026-05-25

### Core Stability & Security
-   Proactively upgraded core dependencies and underlying libraries to ensure maximum stability and mitigate potential future security risks associated with outdated packages – relevant in the current IT landscape

### Features & Improvements
-   Clarified configuration and service names of extension settings
-   Improved the positioning algorithm for route nodes on the Navigation map
-   Improved node selection UX by switching to a linear viewport transition animation without zoom-in/out effects

### Fixes & Performance
-   Fixed usage of extension settings
-   Optimized performance of node connection gradient-path and node-viewing animations in the WebView graphs

### User Feedback & Polls
-   Introduced a one-time welcome message appearing upon the first WebView launch after an update
-   Launched polls regarding the naming of core tabs and visual node logos in the WebView. We invite all users to cast their votes and help shape the extension UI via the links in the new welcome notification, our Discussions page, or via the [direct Polls link](https://github.com/orgs/GraphLens/discussions/categories/polls).


## [0.3.4] - 2026-04-18

### Maintenance

#### Legal & Licensing
-   Updated EULA to [version 1.3](./LICENSE.txt), assigning IP rights to Synergy Spectrum Labs LLC, and renamed the file to `LICENSE.txt`
-   Refined Copyright notices and applied trademark symbols (™)

#### Documentation
-   Rearranged badges in `README.md`, added the "Commercial Use – Free" badge, and removed retired VS Code Marketplace dynamic badges
-   Updated internal links to reflect the new license files
-   Renamed the main logo file for better consistency


## [0.3.3] - 2026-03-28

### Features

#### Core
-   Implemented `loadChildren` processing for dynamic default imports of lazy-loaded modules
-   Enhanced resolution of specific redirect routes among parent routes with parameters, wildcard segments, query-parameters and hash segments

#### UI Improvements
-   Added warning messages for missing or unresolved route payloads (components, modules) and redirects across route nodes in the TreeView and Navigation map on the WebView
-   Changed missing redirect path placeholder to `'unresolved redirect'` and set missing route payloads message to `'unresolved payload'`
-   Added display of missing route payloads and redirects as Warning instead of Error level for better UX


## [0.3.2] - 2026-03-28

### Features
-   Added support for components and directives with no selector, displaying them with `'<ng-component />'` and `'[<directive>]'` placeholders respectively
-   Added support for missing redirect routes with `'unset-redirect'` path placeholder

### Fixes & Performance
-   Enhanced `loadComponent` processing to fully support dynamic imports with default exports
-   Added safeguards for project data access and route operations to improve overall stability
-   Optimized component `styleUrls` processing

### Maintenance & SEO
-   Added the official project site https://graphlens.dev to the extension manifest


## [0.3.1] - 2026-03-17

### Features
-   Implemented auto-arranging node positions for the Module hierarchy and Component tree graphs
-   Combined Standard and Routing legends into one entry

### Fixes
-   Added an extra safeguard using the optional chaining operator to the `entity` project property to prevent potential bugs
-   Corrected and improved the resolution of soft in-class connections and components not linked to the root component on the Component tree graph

### Documentation
-   Updated the Core Philosophy section to better reflect the project's vision
-   Updated the project name in the License for consistency


## [0.3.0] - 2026-03-13

### 🌀 Beyond the Visible Release

### Features

#### Core & Performance
-   Implemented comprehensive support for directives and selector variations, now fully analyzed and displayed on the Component Tree graph
-   Optimized definition and reference resolution using a lookup table and polling with stepped backoff, improving the overall exploration process
-   Added major Angular version resolution and a new setting for its fallback value

#### Visualization & UI/UX
-   Added visualization for soft in-class connections, displayed as dotted lines on the Component Tree
-   Added visualization for self-connections to support recursive component structures
-   Updated layout, connection settings, and legends for the Component Tree to accommodate new entity types and connections
-   Optimized auto-closing behavior for layout and connection popovers when switching panels

### Fixes
-   Resolved a memory leak caused by canceling an ongoing workspace exploration
-   Enhanced internal safeguard for accessing project data to improve overall stability

### Documentation
-   Refined badges and overall documentation for better readability
-   Introduced the "Core Philosophy" section, outlining the principal concepts driving the project

### Identity & SEO
-   Unveiled a new extension logo and redesigned Marketplace page
-   Refined extension description and updated keywords list for better discovery

Released on Friday the 13th — a tribute to the <i>F<sub>7</sub></i> Fibonacci sequence and the natural growth of code ✨


## [0.2.3] - 2026-02-16

### Features

#### Core Stability & Performance
-   Implemented skipping logic for specific elements and interpolations
-   Implemented namespace processing and filtering
-   Enhanced single-line element parsing accuracy
-   Optimized standard elements filtering
-   Set explicitly `"extensionKind"` to `["workspace"]` to ensure compatibility with Cloud IDEs

### Documentation

#### Updated README
-   Added badges for Open VSX Virification, VirusTotal scanning, and GitHub Discussions
-   Added badge for Total downloads and installs metric
-   Moved additional badges to a dropdown in the badges section


## [0.2.2] - 2026-02-06

### Features

#### UI/UX
-   Added global Refresh button in the WebView
-   Improved styling of the home button in the graph toolbar

### Documentation

#### Updated README
-   Added badge for Open VSX Registry downloads metric
-   Improved English grammar

### Maintenance & SEO
-   Added QnA link
-   Updated extension manifest with new keywords for better discovery
-   Updated Git repository and homepage links


## [0.2.1] - 2026-01-31

### Localization
-   Improved English terminology and grammar

### Documentation

#### Updated README
-   Added Quick Start Guide links
-   Added new repository status badges for GitHub last commit, issues, and downloads metrics
-   Improved badges for VS Code Marketplace metrics


## [0.2.0] - 2026-01-25

### 🎉 New Visualization Update

### Features

#### Core
-   Support for component content projection
-   Enhanced component selector matching strategy

#### Visualization & UI/UX
-   Visualization of content projections as dashed lines on the Component Tree graph
-   Display of content projections in the Structure Tree view
-   Popover menus with individual layout/connection settings and legends for each graph panel
-   Redesigned Toolbar: moved algorithm settings to a new Graph Settings popover component

**Check the example below:**
<details>
    <summary>📸 Content projections example</summary>
    <img src="https://raw.githubusercontent.com/GraphLens/graphlens/main/assets/content-projection.jpg" alt="Content projections example" width="600">
    <ul>
        <li>1 – Connections representing component content projections</li>
        <li>2 – Toggle switch for visualizing content projections with legends</li>
        <li>3 – Layers & Connections button in Toolbar; also controls external entities visibility and includes other options for Navigation Map graph</li>
        <li>4 – Graph settings button, currently contains only layout algorithm settings</li>
    </ul>
</details>

### Fixes
-   Improved code fragment slicing to correctly handle self-closing tags and comments in templates
-   Fixed parsing for HTML and JSON code fragments without a trailing newline

### Chores
-   Deactivated seasonal holiday atmosphere and preserved for future use

### Documentation

#### Updated README and LICENSE
-   Added new badges for GitHub stars and VS Code Marketplace metrics
-   Added feedback and contribution links in the Updates section
-   Updated Current Limitations section regarding Content projection and Directive support
-   Updated LICENSE and Copyright years range


## [0.1.10] - 2026-01-18

### Fixes

#### Template Parser
-   Expanded and updated attribute parsing to fully support namespaces and property access syntax.
-   Implemented case-insensitive element matching for more reliable component detection.


## [0.1.9] - 2026-01-12

### Documentation

#### Updated README
-   Added Roadmap links

### Demo

#### UI Improvements
-   Updated demo page titles in `index.html` files


## [0.1.8] - 2026-01-06

### Fixes & Improvements

#### Enhanced processing of application config
-   Added safeguard and warning notification for application project configurations with no `architect`, `architect.build` or  `architect.build.options` properties in the `angular.json` ([#2](https://github.com/GraphLens/graphlens/issues/2))
-   Improved other config safeguards
-   Added notification for case of missing HTML entry point
-   Improved readability of notification messages

### Documentation

#### Updated README
- Enhanced and simplified the "Disclaimer" section
- Clarified the "Current Limitations" section by adding "Configurations" entry
- Refined descriptions for "Project Types", "Monorepos", and "Frameworks"


## [0.1.7] - 2026-01-04

### Documentation

#### Updated README
-   Refined the "Definition & Purpose", "Features" and "TypeScript Language Server" sections for better clarity and readability.
-   Added "FAQ" and "Notes & Terminology" sections.

#### Updated project governance files
-   Refined GitHub Issue templates.


## [Unreleased] - 2026-01-03

### Documentation

-   Added contribution guidelines `CONTRIBUTING.md`.
-   Added GitHub Issue Templates `BUG_REPORT.md` and `FEATURE_REQUEST.md`.


## [0.1.6] - 2026-01-03

### Documentation

#### Updated README
-   Added interactive Marketplace badges of installs and rating, and added links to all badges.
-   Updated top links for better readability.
-   Added a link to "Current limitations" in the "Disclaimer" section.
-   Refined the "Current limitations" list for better clarity and readability.


## [0.1.5] - 2025-12-31

### New Year Release 🎄❄️✨

#### Holiday Atmosphere in the WebView
-   Added New Year decorations and animations: garlands, falling snow, and Santa hats on root nodes. To enable these features check the "General info" panel.
-   Internal improvements for better UX.

#### Core & Architecture
-   Implemented bidirectional communication to persist settings between the Extension and WebView


## [0.1.4] - 2025-12-30

### Documentation

#### Updated README
-   New Demo Content: added "Demo" and "New to GraphLens?" linking to the demo repository.
-   Current Limitations: clarified lack of support for Angular SSR.
-   Improved readability.


## [0.1.3] - 2025-12-27

### Documentation & License

#### Updated LICENSE to v1.2
-   Explicitly included Tree views results in the list of outputs owned by the user.
-   Reordered clauses in Section 2 for better logical flow.

#### Updated README
-   Aligned "License" section with LICENSE v1.2.
-   Improved readability.
-   Updated version badges.


## [0.1.2] - 2025-12-27

### Documentation & License

#### Updated LICENSE to v1.1
-   Added clause **2(e)** explicitly prohibiting automated data extraction and scraping of internal structures.
-   Clarified author's rights regarding future commercial or enterprise editions.

#### Updated README
-   Aligned "License" section with LICENSE v1.1.
-   Refined "Current Limitations" list: removed redundant wording and clarified IDE support plans.
-   Updated version badges.


## [0.1.1] - 2025-12-26

-   Improved README readability.
-   Fixed demonstration animation link in README.


## [0.1.0] - 2025-12-25

### 🎉 Initial Release
First public beta release of **GraphLens** — the Interactive architecture visualizer for Angular projects.

### Features

#### Graphs Visualization
-   **Architecture Layout:** Comprehensive visualization of Angular Modules, Components, and Routing levels.
-   **Interactions Highlight:** Select any node to trace its specific relationships.
-   **Context Actions:** Seamless navigation to source code, Tree View focusing, and other graph tools.

#### Tree View in Activity Bar
-   **Project Structure:** Quick overview of project structure and entities.
-   **Context Menu:** Convenient navigation and context actions via right-click.
-   **Entity Locator:** Quick jump to the entity's location on the graph.

#### User Experience
-   **Privacy-First Analysis:** All computations are performed locally without AI models or data transmission.
-   **Theme Support:** Full support for VS Code High Contrast, Dark and Light themes.

### Limitations
* Supports Angular v2+ only. React and Vue are not supported.
* Nx Monorepo specific tools are not yet supported.
* Angular libraries are not supported yet.
* The graphs do not update automatically upon file save.
