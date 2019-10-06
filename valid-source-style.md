Following sources can be parsed:

**Component usage in JSX**

```typescript
export default () => {
  return (
    <div>
      <FormattedMessage id="WELCOME_TO_UMI_WORLD" values={{ name: '小伙子' }} />
      <FormattedHTMLMessage id="WELCOME_TO_UMI_WORLD" values={{ name: '小伙子' }} />
    </div>
  )
}
```

**API usage**

```typescript
export default () => {
  return (
    <div>
      {formatMessage({
        id: WELCOME_TO_UMI_WORLD,
        values: {{ name: '小伙子' }}
      })}
      {formatHTMLMessage({
        id: WELCOME_TO_UMI_WORLD,
        values: {{ name: '小伙子' }}
      })}
    </div>
  )
}
```