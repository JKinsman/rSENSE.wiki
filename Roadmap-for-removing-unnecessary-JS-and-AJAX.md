This document is for recording thoughts and conclusions about where and how JS and AJAX should be minimized (removed) from the current design.

### X#index
I don't think we reached a consensus here - either some work should be done to further deduplicate the infinite scrolling code, or these pages should become dumb forms which produce paginated search results.

### project#show
This page is the main offender in terms of unnecessary JS and AJAX. Some amount of it is fairly minimal and visually pleasing (things like deleting datasets and buttons that disable saved on selection), but there are two major issues here:
1. File upload. Right now its a mess of form after form in modals. Maybe this should just become a series of form pages. This includes file upload and google upload - manual entry already has its own page, and while a bit JS heavy works well and shares code with dataset#edit.
2. Field editing. The system in place now is a total nightmare, if it got its own page for the purpose of editing, things might go a lot better in terms of code. We would need to make sure the template from file worked consistently with whatever changes were made to file upload as well.

### visualization#show,displayVis
These obviously need JS to function, but the jquery tabs should be killed if possible, and the fate of dataset descriptions really needs to be discussed.

### user#show
The 'my stuff' interface here needs a facelift. Badly.

### In General
We have in-place editing options all over the place (first name, title, content, etc etc...). Should these stay mostly as is and only de-ajax the large unwieldy chunks? or should everything gain an edit page?