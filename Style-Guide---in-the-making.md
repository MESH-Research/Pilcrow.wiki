# Style Guide
This is an area where we are capturing decisions made for the Pilcrow interface to enable consistency of look and to save time from revisiting the same questions. It is being built as we go and is a work in progress. There may be another style guide created to act as a code repository for certain items, such as buttons.

## Interface Items
### Buttons
* Text in a button will not be all caps, because the screen reader will read out each letter like an abbreviation. Instead, we'll use Title Case.

### Color
* All colors will pass the [WebAim Color Contrast Checker](https://webaim.org/resources/contrastchecker/) at AA level

#### Color Palette Hex Codes

| Class Name    | Hex Code   |
| ------------- | --------   |
| primary       | `#2f5496`  |
| secondary     | #032C73  |
| med-blue      | #2ea3f2  |
| active        | #77beed  |
| accent        | #520bbd  |
| positive      | #537b3d  |
| dark-grey     | #525252  |
| negative      | #ad347c  |
| su-light-grey | #F3F4F7  |
| light-grey    | #ccd3e0  |
| blu-highlight | #C9E5F8  |
| highlight     | #F8DB8B  |
| white         | #ffffff  |
| black         | #000000  |

#### Color Accessibility Charts

- [Light Mode](https://contrast-grid.eightshapes.com/?version=1.1.0&background-colors=&foreground-colors=%23FFFFFF%0D%0A%23F3F4F7%0D%0A%23C9E5F8%0D%0A%23F8DB8B%0D%0A%23CCD3E0%0D%0A%23F2C037%0D%0A%2377BEED%0D%0A%23D39E0D%0D%0A%232EA3F2%0D%0A%23537B3D%0D%0A%23AD347C%0D%0A%232F5496%0D%0A%23520BBD%0D%0A%2323394E%0D%0A%23032C73%0D%0A%23000000&es-color-form__tile-size=compact&es-color-form__show-contrast=aaa&es-color-form__show-contrast=aa&es-color-form__show-contrast=aa18&es-color-form__show-contrast=dnp)
- [Dark Mode](https://contrast-grid.eightshapes.com/?version=1.1.0&background-colors=&foreground-colors=%23FFFFFF%0D%0A%23F3F4F7%0D%0A%23C9E5F8%0D%0A%23F8DB8B%0D%0A%23CCD3E0%0D%0A%23D8C0FB%0D%0A%23F2C037%0D%0A%2377BEED%0D%0A%23E4A0C6%0D%0A%238FBC76%0D%0A%23D39E0D%0D%0A%239F65F6%0D%0A%23537FCA%0D%0A%23537B3D%0D%0A%23873EF4%0D%0A%23666666%0D%0A%23AD347C%0D%0A%2337586D%0D%0A%230E476C%0D%0A%233D3D3D%0D%0A%2323394E%0D%0A%2319294D%0D%0A%230F192E%0D%0A%2302173B%0D%0A%230A111F%0D%0A%23000000&es-color-form__tile-size=compact&es-color-form__show-contrast=aaa&es-color-form__show-contrast=aa&es-color-form__show-contrast=aa18&es-color-form__show-contrast=dnp)

#### Light Mode Color Palette Accessibility Guide

![000000-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/000000-guide.svg)
![032C73-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/032C73-guide.svg)
![520BBD-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/520BBD-guide.svg)
![525252-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/525252-guide.svg)
![2F5496-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/2F5496-guide.svg)
![537B3D-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/537B3D-guide.svg)
![AD347C-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/AD347C-guide.svg)
![2EA3F2-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/2EA3F2-guide.svg)
![77BEED-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/77BEED-guide.svg)
![CCD3E0-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/CCD3E0-guide.svg)
![FAD980-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/FAD980-guide.svg)
![C9E5F8-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/C9E5F8-guide.svg)
![F3F4F7-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/F3F4F7-guide.svg)
![FFFFFF-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/FFFFFF-guide.svg)

#### Dark Mode Color Palette Accessibility Guide



### Dropdown Menus
### Fonts
- Sans-Serif: Atkinson Hyperlegible 
- Serif: Georgia
#### Font Sizes
- Regular text: 16px
- Large text: 20px
### Search Fields
### User Lists
* List items will have a thin border without any rounded corners.
* Example code to generate a user list:
```
<user-list
  ref="reference-for-jest-attributes"
  data-cy="reference-for-cypress-attributes"
  :users="array-of-users"
  :actions="[
    {
      ariaLabel: 'value-for-aria-label',
      icon: 'name-of-qicon',
      action: 'reference-for-action',
      help: 'help-text',
      cyAttr: 'reference-for-list-item-cypress-attributes',
    },
  ]"
  @actionClick="reference-to-function-name"
/>
```
* Example user list component.

![Example user list component](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/user-list.png)
* Border color used for the user list: `rgba(0, 0, 0, 0.12)`.

* User information is positioned to the right in the list item.
* When the list contains icons they are positioned to the left in the list item.


### Tables
* There will be a thin line outlining all rows within a table
## Terminology
