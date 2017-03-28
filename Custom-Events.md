Temporary. Explanation will go here.

## Global Events
Name | Description
------------ | ------------
BAG_UPDATE_SIZE (_bagID_) | Size of a bag has changed
BAG_UPDATE_CONTENT (_bagID_) | Items in a bag have changed
BANK_OPENED | Bank was opened and all of other loading events have finished


Name | Sent by | Used by | Description
------------ | ------------- | ------------- | ------------
UPDATE_ALL | Options | All components | Update frames and every UI component
FLASH_FIND (_itemID_) | _item_ | _item_ | Flash every item with the given _itemID_
SEARCH_CHANGED | Search boxes | _item_ | The global text search query has been changed

:bulb: `UPDATE_ALL` can be fired by calling `Addon:UpdateFrames()`

## Frame Events
Name | Sent by | Used by | Description
------------ | ------------- | ------------- | ------------
PLAYER_CHANGED | _playerDropdown_ | Multiple components | The player to be displayed has been changed
BAG_FRAME_TOGGLED | _bagToggle_ | _bagFrame_, _frame_ | The _bagFrame_ has been toggled on/off
FILTERS_CHANGED | Filtering components | _itemFrame_ | The item filtering parameters have been changed
ITEM_FRAME_RESIZED | _itemFrame_ | _frame_ | The _itemFrame_ dimentions have changed
BAG_TOGGLED (_bagID_) | _bag_ | _itemFrame_ | The items in the given bag slot have been toggled
FOCUS_BAG (_bagID_) | _bag_ | _item_ | The items in the given bag slot should be highlighted