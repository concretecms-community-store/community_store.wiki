At this point in time the focus is on bug fixing and stability. In the near future, further features will be added. If you wish to work on an item please indicate this via an issue to avoid duplication of efforts.

## Priority development (not required to have a fully functioning shop but expected features)
- [x] Additional Order attributes - complete, but may need some work in emails
- [x] <del>Discount codes should be able to be directly entered on checkout screen</del>
- [ ] Size options on Product and Product List blocks to control thumbnail/image sizes
- [x] <del>Custom sort orders for categories/groups</del>
- [x] <del>Additional entered/selectable Product options, offer text, textarea, checkbox, hidden as well as existing select option (e.g. 'Name to write on card')</del>
- [ ] Automatic number of products in categories to be stored against attributes, page list template to support
- [x] <del>Drop down option to re-order product list blocks (common across other ecommerce systems)</del>
- [ ] Translations probably need updating

## Important complex development (future work based on feature requests and discussion)
- [ ] Data export CSVs - (maybe as a separate add-on)
- [x] Replace all manual SQL queries with doctrine equivalents - good enough
- [x] Related products panel/block (being working on)
- [ ] Check for any payment methods before deleting package (ask them to be deleted first)
- [ ] Product filter and/or advanced search (price range, category filter)
- [ ] Develop SASS/LESS files for core shop output to aid in custom styling
- [ ] PSR-2 for all code

## Considerations
- Move cart to database, for recovering carts, perhaps both, needs discussion
- Swap to using thumbnail from file manager for lists?
- Associate logos with shipping methods (useful ?)
- Integration with - https://www.easypost.com/ - [complete](https://github.com/concrete5-community-store/community_store_easypost)
- Product option set (pre configured options)