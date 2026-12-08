# MageSuite_NavigationMegaDropdown

## Overview

- Module: `MageSuite_NavigationMegaDropdown`
- Namespace: `MageSuite\NavigationMegaDropdown`
- Package: `creativestyle/magesuite-navigation-mega-dropdown`
- GitLab repo: `magesuite/navigation-mega-dropdown`
- Project: reusable MageSuite module
- Depends on:
  - `MageSuite_Navigation`: the `Navigation` block, `Navigation\Item` model and `Navigation\Builder` it plugs into
  - theme-creativeshop (not declared, frontend only): `MageSuite_Navigation/templates/main/*.phtml` and `components/navigation/navigation-mega-dropdown.ts` render the `all-categories` item and the third-level limit
- Admin config: MageSuite tab, section `navigation`, group `mega_dropdown`
- ACL: `MageSuite_NavigationMegaDropdown::config_navigation`
- Config reader: `Helper/Configuration.php`

## Summary

Turns the MageSuite desktop main navigation into a mega dropdown: an "All Categories" item built from the store root category holds the whole category tree, while the main bar shows only categories flagged with the `include_in_main_bar` attribute. It also limits the number of third-level categories shown per flyout column, with a "more..." link rendered by the theme.

## Features

### 1. "All Categories" item and main bar filter

- Entry: `Plugin/Block/Navigation/AddMegaDropdownNavigation.php`, `afterGetItems` on `MageSuite\Navigation\Block\Navigation`, global `etc/di.xml`, sortOrder 10
- Config: `navigation/mega_dropdown/is_enabled` (default `0`), `all_categories_label` (default `All Categories`), store scope
- DB: category EAV attribute `include_in_main_bar` (int, boolean, store scope, default `0`), created by legacy `Setup/InstallData.php`; toggle in `view/adminhtml/ui_component/category_form.xml`
- Logic:
  - desktop navigation only (`getNavigationType() == Builder::TYPE_DESKTOP`); mobile is untouched
  - first item: root category of the store, identifier `all-categories`, label from config, sub items = the full original item list
  - then only the original top-level items whose category has `include_in_main_bar = 1`
  - `Model/Navigation/Item.php` is a preference for `MageSuite\Navigation\Model\Navigation\Item` that adds only `isIncludedInMainBar()`
- Gotchas:
  - with the feature on and no category flagged, the bar shows only the "All Categories" item
  - the theme detects the mega dropdown JS (`NavigationMegaDropdown`) by `data-category-identifier="all-categories"`; the identifier must stay as it is
  - the attribute reaches the item because `MageSuite\Navigation\Service\Navigation\Builder` loads categories with `addAttributeToSelect('*')`; narrowing that select would silently hide all categories from the bar
  - the navigation block HTML is cached (cache key: name, type, store, currency, login state, no config value); clean the navigation cache after toggling the option

### 2. Third-level category limit

- Entry: `Plugin/Block/Navigation/AddThirdLevelLimit.php`, `aroundGetData` on `MageSuite\Navigation\Block\Navigation`, global, sortOrder 10
- Config: `navigation/mega_dropdown/third_level_limit`, default `99`
- Logic:
  - any `getData('third_level_limit')` (also the magic `getThirdLevelLimit()`) returns the config value; all other keys pass through
  - the theme templates (`main/bar.phtml`, `flyout.phtml`, `list.phtml`) cut the list and add a "more..." link to the parent category
- Gotchas:
  - applies even when `is_enabled` is `0`, and overrides a `third_level_limit` set in layout XML

## Known inaccuracies

- `etc/module.xml` keeps `setup_version` and the attribute is created by legacy `Setup/InstallData.php`, not a data patch
- `ALL_CATEGORIES_ITEM_IDENTIFIER` is duplicated in `AddThirdLevelLimit`, where it is unused

## Tests

- `Test/Integration/Block/NavigationTest.php`: structure with the feature on (all-categories item first, only flagged categories in the bar); fixture `Test/Integration/_files/categories.php`
- `Test/Integration/Helper/ConfigurationTest.php`: config defaults
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-navigation-mega-dropdown/Test/` (run as in `mgs-cli`)
- Not covered: the third-level limit plugin, mobile navigation being unaffected
