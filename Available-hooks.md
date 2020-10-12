You can use various hooks in your addons:
| Hook | Description |
| ------------- |-------------|
| init | adding your own $txt variables, loading scripts and styles |
| blockOptions | adding your block parameters |
| pageOptions | adding your page parameters |
| prepareEditor | adding any code on block/page editing area |
| validateBlockData | adding your own validating data when block adding/edition |
| validatePageData | adding your own validating data when page adding/edition |
| onPageSaving | custom actions on saving/edition pages |
| onPageRemoving | custom actions on removing pages |
| prepareBlockFields | adding custom fields to the block post area |
| preparePageFields | adding custom fields to the page post area |
| parseContent | parsing content of custom block/page types |
| prepareContent | adding custom content of your addon |
| addSettings | adding your own settings of your addon |
| onSettingsSaving | additional actions after settings saving |
| addPanels | adding your own panels into settings |
| fontAwesomeThemes | changing the list of themes supported FontAwesome icons |
| comments | adding your own comment script to the page view |
| credits | adding copyrights of used libraries/scripts, etc. |

Additionally, we have some hooks for **the portal frontpage**:
| Hook | Description |
| ------------- |-------------|
| frontpageCustomTemplate | adding your own templates for the frontpage |
| frontpageAssets | adding your own scripts and styles on the frontpage |
| frontTopics | adding custom columns, tables, wheres and parameters in _getTopicsFromSelectedBoards_ function |
| frontTopicsOutput | various manipulations with query results in _getTopicsFromSelectedBoards_ function |
| frontPages | adding custom columns, tables, wheres and parameters in _getActivePages_ function |
| frontPagesOutput | various manipulations with query results in _getActivePages_ function |
| frontBoards | adding custom columns, tables, wheres and parameters in _getSelectedBoards_ function |
| frontBoardsOutput | various manipulations with query results in _getSelectedBoards_ function |