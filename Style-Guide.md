# Style Guide

This is an area where we are capturing decisions made for the Pilcrow interface to enable consistency of look and to save time from revisiting the same questions. It is being built as we go and is a work in progress. There may be another style guide created to act as a code repository for certain items, such as buttons.

## Interface Items

### Buttons

Text in a button will not be all caps, because screen readers will likely read out each letter like an abbreviation. Instead, Title Case is preferred.

### Dropdown Menus

### Fonts

- Sans-Serif: Atkinson Hyperlegible 
- Serif: Georgia

#### Font Sizes

- Regular text: 16px
- Large text: 20px

### Search Fields

### Lists

<img alt="Screenshot of a list in light mode featuring three items with separators between them. Each item has a title and paragraph-length description. There are no borders." width=375 src="https://github.com/MESH-Research/Pilcrow/assets/2668987/09a0f5cb-caa3-41e5-a05c-3fb590ff9931" />

Lists should have no borders. They can use separators. 

Example code to make a list: 

```
<q-list
  class="full-width"
  separator
  data-cy="my_list"
>
  <q-item-section>
    <q-item-label>
      Item Name
    </q-item-label>
  </q-item-section>
</q-list>
```

See [Quasar documentation](https://quasar.dev/vue-components/list-and-list-items#qlist-api) for more info. 

#### User Lists

<img alt="Screenshot of a user list in light mode featuring three items. Each item has an avatar, name, and byline. There are no borders or separators." width=375 src="https://github.com/MESH-Research/Pilcrow/assets/2668987/1543aa64-02cb-40a7-9456-cea25899fdaa" />

User lists should not use borders or separators. Avatars within user list items should appear on the left-side of the item and the text content should appear to the right of the avatars. 

Example code to generate a user list:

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

### Tables

There will be a thin line outlining all rows within a table.

## Terminology

## Color

Any used color combinations should pass the [WebAim Color Contrast Checker](https://webaim.org/resources/contrastchecker/) at AA level.

#### Color Palette Hex Codes

| Class Name         | Hex Code  | Sample |
| ------------------ | --------  | ------ |
| primary            | `#2f5496` | ![color-chip-24px-primary](https://github.com/MESH-Research/Pilcrow/assets/2668987/a7801715-95f1-4f52-99d8-40302b64fce5) |
| secondary          | `#032C73` |  | 
| active             | `#77beed` |
| med-blue           | `#2ea3f2` |
| accent             | `#520bbd` |
| positive           | `#537b3d` |
| negative           | `#ad347c` |
| highlight          | `#F8DB8B` |
| blu-highlight      | `#C9E5F8` |
| xlight-grey        | `#F3F4F7` |
| light-grey         | `#ccd3e0` |
| dark-grey          | `#F2C037` |
| warning            | `#23394E` |
| dark-warning       | `#D39E0D` |
| dark               | `#0A111F` |
| dark-primary       | `#537FCA` |
| dark-secondary     | `#537FCA` |
| accent-dark        | `#873EF4` |
| dark-accent-text   | `#9F65F6` |
| accent-link        | `#D8C0FB` |
| dark-1             | `#0F192E` |
| dark-2             | `#19294D` |
| dark-3             | `#0E476C` |
| dark-4             | `#37586D` |
| dark-5             | `#3D3D3D` |
| dark-6             | `#666666` |
| white              | `#ffffff` |
| black              | `#000000` |


#### Color Accessibility Charts

- [Light Mode](https://contrast-grid.eightshapes.com/?version=1.1.0&background-colors=&foreground-colors=%23FFFFFF%0D%0A%23F3F4F7%0D%0A%23C9E5F8%0D%0A%23F8DB8B%0D%0A%23CCD3E0%0D%0A%23F2C037%0D%0A%2377BEED%0D%0A%23D39E0D%0D%0A%232EA3F2%0D%0A%23537B3D%0D%0A%23AD347C%0D%0A%232F5496%0D%0A%23520BBD%0D%0A%2323394E%0D%0A%23032C73%0D%0A%23000000&es-color-form__tile-size=compact&es-color-form__show-contrast=aaa&es-color-form__show-contrast=aa&es-color-form__show-contrast=aa18&es-color-form__show-contrast=dnp)
- [Dark Mode](https://contrast-grid.eightshapes.com/?version=1.1.0&background-colors=&foreground-colors=%23FFFFFF%0D%0A%23F3F4F7%0D%0A%23C9E5F8%0D%0A%23F8DB8B%0D%0A%23CCD3E0%0D%0A%23D8C0FB%0D%0A%23F2C037%0D%0A%2377BEED%0D%0A%23E4A0C6%0D%0A%238FBC76%0D%0A%23D39E0D%0D%0A%239F65F6%0D%0A%23537FCA%0D%0A%23537B3D%0D%0A%23873EF4%0D%0A%23666666%0D%0A%23AD347C%0D%0A%2337586D%0D%0A%230E476C%0D%0A%233D3D3D%0D%0A%2323394E%0D%0A%2319294D%0D%0A%230F192E%0D%0A%2302173B%0D%0A%230A111F%0D%0A%23000000&es-color-form__tile-size=compact&es-color-form__show-contrast=aaa&es-color-form__show-contrast=aa&es-color-form__show-contrast=aa18&es-color-form__show-contrast=dnp)

#### Light Mode Color Palette Accessibility Guides

![000000-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/light-mode-guides/000000.png)
![032C73-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/light-mode-guides/032C73.png)
![23394E-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/light-mode-guides/23394E.png)
![520BBD-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/light-mode-guides/520BBD.png)
![2F5496-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/light-mode-guides/2F5496.png)
![AD347C-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/light-mode-guides/AD347C.png)
![537B3D-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/light-mode-guides/537B3D.png)
![2EA3F2-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/light-mode-guides/2EA3F2.png)
![D39E0D-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/light-mode-guides/D39E0D.png)
![77BEED-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/light-mode-guides/77BEED.png)
![F2C037-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/light-mode-guides/F2C037.png)
![CCD3E0-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/light-mode-guides/CCD3E0.png)
![F8DB8B-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/light-mode-guides/F8DB8B.png)
![C9E5F8-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/light-mode-guides/C9E5F8.png)
![F3F4F7-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/light-mode-guides/F3F4F7.png)
![FFFFFF-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/light-mode-guides/FFFFFF.png)


#### Dark Mode Color Palette Accessibility Guides

![000000-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/dark-mode-guides/000000.png)
![0A111F-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/dark-mode-guides/0A111F.png)
![02173B-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/dark-mode-guides/02173B.png)
![0F192E-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/dark-mode-guides/0F192E.png)
![19294D-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/dark-mode-guides/19294D.png)
![23394E-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/dark-mode-guides/23394E.png)
![3D3D3D-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/dark-mode-guides/3D3D3D.png)
![0E476C-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/dark-mode-guides/0E476C.png)
![37586D-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/dark-mode-guides/37586D.png)
![AD347C-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/dark-mode-guides/AD347C.png) 
![666666-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/dark-mode-guides/666666.png)
![873EF4-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/dark-mode-guides/873EF4.png)
![537B3D-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/dark-mode-guides/537B3D.png)
![537FCA-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/dark-mode-guides/537FCA.png)
![9F65F6-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/dark-mode-guides/9F65F6.png)
![D39E0D-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/dark-mode-guides/D39E0D.png)
![8FBC76-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/dark-mode-guides/8FBC76.png)
![E4A0C6-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/dark-mode-guides/E4A0C6.png)
![77BEED-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/dark-mode-guides/77BEED.png)
![F2C037-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/dark-mode-guides/F2C037.png)
![D8C0FB-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/dark-mode-guides/D8C0FB.png)
![F8DB8B-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/dark-mode-guides/F8DB8B.png)
![C9E5F8-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/dark-mode-guides/C9E5F8.png)
![F3F4F7-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/dark-mode-guides/F3F4F7.png)
![FFFFFF-Guide](https://github.com/MESH-Research/Pilcrow/blob/master/docs/wiki-images/dark-mode-guides/FFFFFF.png)