#1.7.10
###2.2.1
* Fixed blocks opening when not formed
* Fixed banks not removing tile entities
* Fixed crash with no IC2 installed

###2.2.0
**You must delete the config directory again. Sorry**
* Added achievements
* Added redstone input and output blocks. Useable in all cores
* Added storage system
* Added storage capacity expansion
* Added storage smashing expansion
* Added storage hopping expansion
* Added storage crafting expansion
* Added storage sorting expansion
* Added storage searching expansion
* Added storage io expansion
* Added storage security expansion
* Added generator 
* Added RF output (for use in generator)
* Added EU output (for use in generator)
* Added config for crusher recipes 
* Added tooltips
* Added more Waila heads
* Added NEI shift click recipe support to storage system crafting
* Added current output to generator tab
* Added more rendering to banks/outputs
* Changed config so disabling systems just removes crafting
* Changed crusher crafting recipe to require a piston
* Changed power banks to open even when not formed
* Changed multiplicity reduce efficiency, divides efficiency by multiplicity 
* Changed generator to consume 100 mb at a time
* Changed fuel provider numbers to a standard number
* Attempted to balance block values further
* Fixed tab rendering glitches 
* Fixed banks and outputs being in the same generator (converting RF to RF)
* Fixed generator active state

###2.1.5
* Added a recipe for the Mana Power Bank. Opps...

###2.1.4
* **All Inventories must be broken before update and replaced. Includes cores, fuel banks, anything**
* **Please delete the config directory. Major changes have been made (sorry)**
* Requires Bookshelf 1.1.2
* Fixed Information tab not displaying correctly on first build/rebuild
* Fixed issue with inventory being ejected when structure is broken
* Fixed some graphs not rendering in NEI
* Fixed fluid bank desync
* Fixed issue with not allowing torches etc on blocks
* Fixed lighting issue with fuel banks
* Fixed NEI backgrounds
* Fixed Waila showing RF tanks on blocks that don't have them
* Fixed blockValues and Crusher recipes not syncing to server versions
* Changed NEI block values to cycle blocks when ignoring meta
* Changed the information tab to display net change in efficiency ticks
* Changed liquid banks to just use the liquid as apposed to sync with an RF storage
* Changed Solid banks to consume the items, not hold a buffer
* Added a config option to disable individual systems
* Added gold and iron dust if none are present (for those without many mods)
* Added Botania Mana fuel bank for all you botanists 
* Added gravel to flint and certus quartz to dust recipes in the crusher
* Added redstone control to I/O ports. Disables the block from doing anything when powered

###2.1.3
* Many Bug Fixes
* New Crusher Texture
* Started Work on Generator Multiblock (WIP)

###2.1.2
* Many bug fixes
* Fixed bonemeal dupe bug
* Added NEI support for block values
* Added IC2 power block
* Added more values for vanilla blocks, please delete your existing values in the config folder

###2.0
* Changed Everything
* All old code is gone, rewritten from scratch
* Fixed all existing bugs from old version
* Improved efficiency
* Added Bookshelf API requirement
* Added furnace and ore processor
* Added version checker
* Made structures require a fuel bank: RF, liquid, or solids
* Added new render to dummies
* Added tabs
* Added priority to fuel banks