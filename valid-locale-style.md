## rule

locale files should follow rule & convention at [locale](https://umijs.org/api/#locale)

Following locales can be parsed:

**key-value pattern**

```typescript
export default {
  name: '名字',
  'menu-1': '菜单一'
}
```

**spread ref pattern**

```typescript
import sidebars from './sidebars'

const menus = {
  menu: '菜单'
}

export default {
  ...menus,
  ...sidebars
}
```