You can use various hooks in your addons:
| Hook | Description |
| ------------- |-------------|
| init | redefining $txt variables, loading scripts, and styles, connection SMF hooks, etc. |
| blockOptions | adding your block parameters |
| pageOptions | adding your page parameters |
| prepareEditor | adding any code on block/page editing area |
| validateBlockData | adding your own validating data when a block adding/editing |
| validatePageData | adding your own validating data when a page adding/editing |
| validatePluginData | adding your own validating data when a plugin adding/editing |
| onPageSaving | custom actions on saving/edition pages |
| onPageRemoving | custom actions on removing pages |
| onBlockSaving | custom actions on saving/edition blocks |
| onBlockRemoving | custom actions on removing blocks |
| prepareBlockFields | adding custom fields to the block post area |
| preparePageFields | adding custom fields to the page post area |
| preparePluginFields | adding custom fields to the plugin post area |
| parseContent | parsing content of custom block/page types |
| prepareContent | adding custom content of your addon |
| addSettings | adding your own settings of your addon |
| saveSettings | additional actions after plugin settings saving |
| addPanels | adding your own settings on the Panels tab |
| addMisc | adding your own settings on the Misc tab |
| addBlockAreas | adding your own tabs into Block area settings |
| addPageAreas | adding your own tabs into Page area settings |
| comments | adding your own comment script to the page view |
| credits | adding copyrights of used libraries/scripts, etc. |

Additionally, we have some hooks for **the portal frontpage**:
| Hook | Description |
| ------------- |-------------|
| frontCustomTemplate | adding your own templates for the frontpage |
| frontAssets | adding your own scripts and styles on the frontpage |
| frontTopics | adding custom columns, tables, wheres and parameters in _getTopicsFromSelectedBoards_ function |
| frontTopicsOutput | various manipulations with query results in _getTopicsFromSelectedBoards_ function |
| frontPages | adding custom columns, tables, wheres and parameters in _getActivePages_ function |
| frontPagesOutput | various manipulations with query results in _getActivePages_ function |
| frontBoards | adding custom columns, tables, wheres and parameters in _getSelectedBoards_ function |
| frontBoardsOutput | various manipulations with query results in _getSelectedBoards_ function |