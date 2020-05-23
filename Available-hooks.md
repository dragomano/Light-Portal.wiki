You can use various hooks for your addons:
* 'init' - can use for adding your own $txt variables, loading scripts and styles
* 'blockOptions' - uses for adding your block parameters
* 'pageOptions' - uses for adding your page parameters
* 'prepareEditor' - uses for adding any code on block/page editing area
* 'validateBlockData' - uses for adding your own validating data when block adding/edition
* 'validatePageData' - uses for adding your own validating data when page adding/edition
* 'prepareBlockFields' - uses for adding custom fields to the block post area
* 'preparePageFields' - uses for adding custom fields to the page post area
* 'parseContent' - uses for parsing content of custom block/page types
* 'prepareContent' - uses for adding custom content of your addon
* 'addSettings' - uses for adding your own settings of your addon
* 'addPanels' - uses for adding your own panels into settings
* 'fontAwesomeThemes' - uses for changing the list of themes supported FontAwesome icons
* 'comments' - uses for adding your own comment script to the page view
* 'credits' - uses for adding copyrights of used libraries/scripts, etc.

Additionally, we have some hooks for **the portal frontpage**:
* 'frontpageAssets' - uses for adding your own scripts and styles on the frontpage
* 'frontTopics' - uses for adding custom columns, tables, wheres and parameters in _getTopicsFromSelectedBoards_ function
* 'frontTopicsOutput' - uses for various manipulations with query results in _getTopicsFromSelectedBoards_ function
* 'frontPages' - uses for adding custom columns, tables, wheres and parameters in _getActivePages_ function
* 'frontPagesOutput' - uses for various manipulations with query results in _getActivePages_ function
* 'frontBoards' - uses for adding custom columns, tables, wheres and parameters in _getSelectedBoards_ function
* 'frontBoardsOutput' - uses for various manipulations with query results in _getSelectedBoards_ function
* 'getFrontpagePlaceholderImage' - uses for adding your own placeholder image in article cards