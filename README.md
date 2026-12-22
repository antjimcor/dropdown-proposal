# One Dropdown to Rule Them All

A proposal for the Lexicon and Clay teams: the same Dropdown for every menu, with three simple rules.

- **Up to 15 items.** A plain menu, as it is today.
- **More than 15 items.** Search on top. It stays in place while the list scrolls.
- **Menus of actions.** Every action has an icon. No search, so 15 actions at most.

## Preview

**[Open the proposal](https://antjimcor.github.io/dropdown-proposal/)**

| CMS: New Asset | DXP: Add to Launch |
| --- | --- |
| [![New menu with a search field on top and items in titled groups](preview/new-asset.jpg)](https://antjimcor.github.io/dropdown-proposal/#cms) | [![Add menu with six types of item in two titled groups](preview/add-to-launch.jpg)](https://antjimcor.github.io/dropdown-proposal/#launch) |

Open an example: [New Asset](https://antjimcor.github.io/dropdown-proposal/#cms) · [Add Field](https://antjimcor.github.io/dropdown-proposal/#fields) · [Row Actions](https://antjimcor.github.io/dropdown-proposal/#actions) · [Add to Launch](https://antjimcor.github.io/dropdown-proposal/#launch)

## Run it locally

No build and no server. Clone or download the repository and open `index.html`.

## What it shows

- **Playground.** Pick an example and change the number of items, the groups and the state (ready, loading or error) to see which rule applies.
- **Guidelines.** Usage, content, behavior and accessibility.
- **What changes in Clay.** What `ClayDropDownWithItems` already does, and what the proposal adds.

## Related

- [Pull request in Lexicon Vanilla](https://github.com/liferay-design/lexicon-vanilla/pull/38), where the proposal is under review.
- [Launches: two ways to add items](https://github.com/antjimcor/launch-item-selector), a prototype that uses the Add to Launch menu.

## Built with

[Lexicon Vanilla](https://github.com/liferay-design/lexicon-vanilla). `tokens*.css`, `components.css` and `icons.js` are unmodified copies of the kit. Styles specific to the proposal are in its page.
