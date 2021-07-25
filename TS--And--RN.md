# 1. Colors
 
 * You need to use colors inline if you want to get DarkMode/LightMode changes

 * Colors name should be the color variety and not the use of the color - 

 Ex:
 <br />

**Bad**  🔴

```
BLACK_BUTTON_BORDER_FOR_INSURANCE
```

 <br />

**Good**  ✅

```
LIGHT_BLACK
```

# 2. Redux
  
  - Don't use direct access to store.getState() inside components, use useSelector.

Ex:
 <br />

**Bad**  🔴

```
 const { language } = store.getState()?.globalStateReducer?.globalState;
```

 <br />

**Good**  ✅

```
const { language } = useSelector((state: RootState) => state?.globalStateReducer?.globalState);
```



