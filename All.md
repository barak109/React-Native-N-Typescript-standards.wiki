start Intro
***Draft only for now**

We all want to have codebases that are easy to maintain, so we start out with the best of intentions to make our codebase (or our corner of the codebase) maintainable and easy to understand. Over time, as a codebase grows, it can become more and more difficult to manage dependencies.

I like to keep my codebases manageable for not only me, but also my teammates, future maintainers, and myself in 6 months. I think we can all agree that this is a great ideal that we should strive for in our codebases. There are a lot of different tools and techniques at our disposal to accomplish this, and I think the best way to achieve it is to make common conventions for the team.


## Table of Contents
* [Files Organization](https://github.com/barak109/code-standart-2.0/wiki/Files-organization)

* [Client Core Principles](https://github.com/barak109/code-standart-2.0/wiki/Core-Principles)

* [Specific To MyAtt Client](https://github.com/barak109/code-standart-2.0/wiki/Specific-To-MyAtt-Client)

* [Unit Tests](https://github.com/barak109/code-standart-2.0/wiki/Unit-Tests)

* [React Native](https://github.com/barak109/code-standart-2.0/wiki/React-Native-Standards)

* [TypeScript](https://github.com/barak109/code-standart-2.0/wiki/TypeScript-Standards)

<br/>
<br/>

<p align="center">
So if you want your team to code like this guy, set and follow conventions.
</p>

<p align="center">
  <img src="https://www.reactnative.guide/assets/images/6/6.0/convention.gif" />
</p>


End Intro

Start-  Files organization
 
# 1. Filename
Name files with .tsx need to be `CamelCase`. E.g. `Accordion.tsx`, `MyControl.tsx`,
Name files with .ts need to be `camelCase`. E.g.  `utils.ts`, `map.ts` etc.

> Reason: Conventional across many JS teams.

<br />

# 2. Use folders
* **Component file in components folder**

* **logic file in utils folder**

 <br />
  Ex: 

        -card
             - components
                          - CardHeader.tsx
                          - CardContent.tsx
           |  
             -  utils
                          - cardLogic.ts
           |
             - Card.tsx

<br />

# 3. Feature folder

We support feature folders to organize new features in our project.

<br />

feature folder must be used per feature : 

<br />

     - privileged by bit philosophy 

<br />

     - must include its own navigation

<br />

     - prefer to include its own state management

<br />

A new feature folder should be created under src/features/myFeatureFolder, and it should contain all stuff that the feature needs including assets (only specifics assets that there is no chance could be reused in other places into the application.)

<br />

![alt text](https://user-images.githubusercontent.com/50053032/126937444-9c381a12-c3a9-4e54-b90e-58c1952a5faa.png
)

<br />

***All the generic files will be outside the featureFolder**

***All the files that we only use in the feature will be in the featureFolder**

**Generics components (carousel, buttons...) must be located under src/components/common/**

# 4. Component logic

<br />

Component logic will be in other file and not in the component file, for example:

<br />

The logic for WelcomeCenter.tsx will be in WelcomeCenterLogic.ts and not inside Welcome center component

<br />

**Bad**  🔴

<br />

WelcomeCenter.tsx

<br />

```js

const WelcomeCenter = () => 
{

const getPartOfTheDay = () =>
{
.... return "morning"
}

return <Text>{getPartOfTheDay()}<Text>

}

```

<br />

**Good**  ✅

<br />

WelcomeCenter.tsx

<br />

```js
import { getPartOfTheDay } from './utils/WelcomeCenterLogic';

const WelcomeCenter = () => 
{

return <Text>{getPartOfTheDay()}<Text>

}

```

<br />

WelcomeCenterLogic.tsx

<br />

```js

export const getPartOfTheDay = () =>
{
.... return "morning"
}

```

<br />

### **Note! - If this logic function is a generic function and can be used in other places, please move it to the root utils folder.**

<br />

# 5. Interfaces

* Types folder - If you have a component of 'Card' and you use inside it only one interface(Props interface) put the interface inside Card.tsx file.
If you have more than one(interface or enum), create a types folder and add it there.

* Generic type - an interface that has been used in multiple places will be added inside @models.

End Files organization

Start Core Principels

# 1. pull requests

### Short and focused PR's:
 
   A PR should have a singular focus. It should do one thing and do it well. The best PRs focus on a single artifact in the repository and 
   the tests to support the change being made to that artifact. If a change needs to span multiple artifacts, that’s ok, but it’s best to 
   break the changes down to the smallest increment where it can logically stand on its own and be understood by the reviewer.

# 2. Core business logic should be in the BE
   
### A. Makes it easy to transition between UI stacks and Web/Mobile:
  If everything not dealing with the User Experience itself is over a backend service, switching to a different technology stack (say from 
  Angular to React, or from WPF to even Flutter) makes the transition all about upgrading the way your users interact with your interface. 
  This takes away the pain of having to rewrite and re-test hundreds of thousands of lines of business logic in a brand new UI framework or 
  even programming language.

### B. On-the-fly updates and rollbacks under your control:
  While this one mostly applies to external-facing client applications where it may be easier to update the backend than having to deploy a 
  new version of an application across devices

### C. Unlimited processing power:
  BE processing power can handle complected and long-run processing, also it can be clone and maintain, so we don't need to worry about 
  clients interface.


End

Start - Specific To MyAtt Client

# 1. Colors

### A.
 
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

 <br />

### B. To see changes

* For using the Colors mechanism you need to use 'useColorScheme();' in the root of your component feature.

```js

import { useColorScheme } from 'react-native-appearance';

export default (): ReactElement => {
  useColorScheme();

  return (
  ...
  );
};

```

 <br />

# 2. i18n - fallback labels

* For fallback labels use our i18n mechanism and there you need to include support with EN and ES.

 <br />

Ex:

 <br />

```js
import { translate } from '@common/utils/i18n';

const { goodMorning, goodAfternoon, goodEvening, goodNight } = translate('welcomeCenter');
```

 <br />

# 3. myAttLogger

* Don't use 'console.log' or 'console.error' to catch errors, use the new logger myAttLogger located in 'myAttLogger.ts'

End 

Start - Unit Tests



# 1. Tests files will be in __tests__ folder and mock files will be in __mocks__ folder

 <br />
  Ex: 

        -card
             - __tests__
                          - Card.test.tsx
           |  
             - __mocks__
                          - Card.mock.json Or Card.mock.ts
           |
             - Card.tsx

 <br />


# 2. Tests and mocks files will be in the same folder as the component 

 <br />

**Bad**  🔴

        -__tests__
                          - Card.test.tsx
                          - Button.test.tsx

        -card
             - Card.tsx
        -button
             - Button.tsx

 <br />

**Good**  ✅

        -card
             - __tests__
                          - Card.test.tsx
           |
             - Card.tsx

        -button
             - __tests__
                          - Button.test.tsx
           |
             - Button.tsx

 <br />


# 3. New tests will be written only with [React Native Testing Library](https://testing-library.com/docs/react-native-testing-library/intro/)

 <br />

Even if the existing file contains enzyme tests, invest the time to write new tests with testing library

 <br />

# 4. Use “it” and start with Should( if you can)

 <br />

 Use “it” rather than “test” and try to start it with "Should" - 
  correct sentence start with it(“Should……”, ()=> ……

 <br />

End

Start - React native standard


### 1. Keep components small and function-specific 🤏

As we all know, with React, it’s possible to have huge components that execute a number of tasks. But a better way to design components is to keep them small. Ideally, a single component should render a specific bit of your page or modify a particular behavior. There are many advantages to this:

* Function-specific components can be standalone, which makes testing and maintenance easier.
* Each small component can be reused across multiple projects.
* With smaller components, it’s easier to implement performance optimizations.
* It’s easier to update smaller components.
* Bigger components have to perform harder and may be difficult to maintain.

**Note:**
**A rule of thumb, don't move to another file any small component,**
**only when you have a lot of components or a big component with a lot of content.**

**e.g 'renderHoursText' as in the example**
 


**Bad**  🔴
```js
const Card = ({}: ): React.ReactElement => {
   
    const renderCircle = () => {
        return (
           <View><View/>
        );
        };
  
// example for long jsx that we should move it to another file
      const renderOpeningHours = () => {
        return (
          <Text maxFontSizeMultiplier={blabla} style={blabla}>
            <Text style={[styles.hoursLabelTextStyle, { color: Colors().SPECIAL_DARK_GREY }]}>
              {hoursLabel}
            </Text>
              <Text style={[styles.hoursLabelTextStyle, { color: Colors().SPECIAL_DARK_GREY }]}>
              {hoursLabel}
              </Text>
            <Text style={[styles.hoursLabelTextStyle, { color: Colors().SPECIAL_DARK_GREY }]}>
              {hoursLabel}
              </Text>
            <Text style={[
              styles.hoursTextStyle,
              {
                color: isOpen
                  ? Colors((isDarkMode && isSelected) ? 'dark' : 'light').DARK_GREEN
                  : Colors((isDarkMode && isSelected) ? 'dark' : 'light').DARK_RED
              }
            ]}>{isOpen ? openLabel : closedLabel}</Text>
            {blabla}
          </Text>
        );
      };
  
// example for long jsx that we should move it to another file
      const renderAccountInfo = () => {
        return (
          <Text maxFontSizeMultiplier={blabla} style={blabla}>
            <Text style={[styles.hoursLabelTextStyle, { color: Colors().SPECIAL_DARK_GREY }]}>
              {hoursLabel}
            </Text>
            <Text style={[styles.hoursLabelTextStyle, { color: Colors().SPECIAL_DARK_GREY }]}>
              {hoursLabel}
            </Text>
            <Text style={[styles.hoursLabelTextStyle, { color: Colors().SPECIAL_DARK_GREY }]}>
              {hoursLabel}
            </Text>
            <Text style={[styles.hoursLabelTextStyle, { color: Colors().SPECIAL_DARK_GREY }]}>
              {hoursLabel}
            </Text>
            <Text style={[styles.hoursLabelTextStyle, { color: Colors().SPECIAL_DARK_GREY }]}>
              {hoursLabel}
            </Text>
            <Text style={[
            ]}>{isOpen ? openLabel : closedLabel}</Text>
            {blabla}
          </Text>
        );
      };

    return (
    <View style ={styles.cardStyle}>
    {renderCircle()}
    {renderOpeningHours()}
    {renderInfoText()}
    </View>
  };
```


**Good**  ✅
```js
import OpeningHours from './components/OpeningHours'
import AccountDetails from './components/AccountDetails'


const Card = ({}: ): React.ReactElement => {
   
// example for short jsx, it's ok to create it in the component
  const renderCircle = () => {
        return (
           <View><View/>
           <View><View/>
        );
        };
   
    return (
    <View style ={styles.cardStyle}>
    <{renderCircle()}>
    <OpeningHours>
    <AccountDetails>
    </View>
  };
```

<br/>

### 2. Put style in 'StyleSheet.create'

* One property can be inline, multiple properties need to be in 'StyleSheet.create'

**Bad**  🔴

```js
const Example = ({}): React.ReactElement => {
   
    return (
    <View style ={{alignItems: 'center', justifyContent: 'space-between', width: 50, height: 200}}>
    </View>
  );
}
```

**Good**   ✅

```js
const Example = ({}): React.ReactElement => {
  return <View style={styles.root}></View>;
};

const styles = StyleSheet.create({
  root: {
    alignItems: 'center',
    justifyContent: 'space-between',
    width: 50,
    height: 200
  },
});

```

<br/>

### 3. Don't destructuring big props

When you have a lot of props to pass to a single component, don't destructuring

**Bad**  🔴

```js
const Card = ({
  width,
  height,
  isLast,
  paddingHorizontal,
  availability,
  distanceLabel,
  hoursLabel,
  storeName,
  isSelected,
  pinLetter,
  futureLabel,
  isOpen,
  themeMode,
  callButton,
  mapButton,
  storeDetailButton,
  accessibilityLabelForIndex,
  label,
  futureStoreStatus,
  openLabel,
  closedLabel
}: CardProps): React.ReactElement => {
  
  return (
    <View style={[{ paddingHorizontal, height }, isLast ? { width: SCREEN_WIDTH } : { width }]}>
    </View>
  );
};
```

**Good**   ✅

```js
const Card = (props: CardProps): React.ReactElement => {
  
  return (
    <View style={[{ paddingHorizontal, height }, isLast ? { width: SCREEN_WIDTH } : { width }]}>
    </View>
  );
};

```

<br/>

### 4. testID prop


testID prop should be camelCase. E.g. 'backButtonText', 'titleText' 

<br/>

## Hooks


### 5. Functional Components over Class Components

React introduced the concept of [Hooks](https://reactjs.org/docs/hooks-intro.html) with version 16.8. React Hooks enable us to use state, lifecycle methods and other React features within a functional component. Previously, these were available only within class components.

For benfits read [here](https://reactjs.org/docs/hooks-intro.html#motivation)

<br/>

### 6. Don't use multiple useState consts

It makes the code longer and you need to do multiple set_nameOfTheState whenever you need a change. 

**A better solution is to split the state into multiple state variables based on which values tend to change together.**

**Bad**  🔴

```js

export const Card = (props) => {
    const [city, setCity] = useState<string>('');
    const [zipCode, setZipCode] = useState<string>('');
    const [address, setAddress] = useState<string>('');
    const [location, setLocation] = useState<string>('');
    const [house, setHouse] = useState<string>('');
    const [firstName, setFirstName] = useState<string>('');
    const [lastName, setLastName] = useState<string>('');
    const [age, setAge] = useState<string>('');
    const [birth, setBirth] = useState<string>('');
    const [gender, setGender] = useState<string>('');
    const [country, setCountry] = useState<string>('');
    const [state, setState] = useState<string>('');
    const [phone, setPhone] = useState<string>('');
    const [email, setEmail] = useState<string>('');
    const [motherName, setMotherName] = useState<string>('');
    const [fatherName, setFatherName] = useState<string>('');
    const [grandpaName, setGrandpaName] = useState<string>('');
    const [sisterName, setSisterName] = useState<string>('');

    return (
        <View/>
    );
};

```

**Good**   ✅

```js

export const Card = (props) => {
   const [location, setLocation] = useState({ city: 0, zipCode: 0, address: 100, gps: 100,house:1 });
   const [user, setUser] = useState({ firstName: 'fd', lastName: 'ds', age: 10, birth: 
   '10.2.12',gender:1,country:'ds',state:'ds',phone:'05',email:'da' })
   const [family, setFamily] = useState({ motherName: 'ds', fatherName: 'a', grandpaName: 'a', sisterName: 'd',house:1 });

    return (
        <View/>
    );
};

```

Support [Link](https://reactjs.org/docs/hooks-faq.html#should-i-use-one-or-many-state-variables)

<br/>

## Redux

### 7. Redux with Hooks
React Redux now offers a set of hook APIs as an alternative to the existing connect() Higher Order Component. These APIs allow you to subscribe to the Redux store and dispatch actions, without having to wrap your components in connect().

These hooks were first added in v7.1.0.

**Use:**

**useSelector() instead mapStateToProps**

**useDispatch() instead mapdispatchtoprops**

For more information: [Redux Hooks](https://react-redux.js.org/api/hooks#usedispatch)

<br/>

### 8. Don't use direct access to store.getState() inside components, use useSelector.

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

 <br />

### 9. Redux Toolkit

   * Each new reducer must be written with [Redux Toolkit](https://redux-toolkit.js.org/)


End

start TypeScript


Key Sections:

* [ESLint](#eslint)
* [Prettier](#prettier)
* [Todo and XXX](#todo-and-xxx)
* [Line Length](#line-length)
* [Variable](#variable-and-function)
* [Class](#class)
* [Interface](#interface)
* [Type](#type)
* [Namespace](#namespace)
* [Enum](#enum)
* [`null` vs. `undefined`](#null-vs-undefined)
* [Single vs. Double Quotes](#quotes)
* [Tabs vs. Spaces](#spaces)
* [Use semicolons](#semicolons)
* [Annotate Arrays as `Type[]`](#array)
* [File Names](#filename)
* [`type` vs `interface`](#type-vs-interface)
* [Reasonable name for parameters](#reasonable-name-for-parameters)
* [Return function type](#return-function-type)


## ESLint

  - Always use a Linter

Linting your code is very helpful for preventing minor issues that can escape the eye during development. 

*In our project we use it and there is already a config for the rules, you just need to install the plugin, and you are free to go.

<br/>

## Prettier

  - Always use a formatter

Formatting your code is very helpful for readability. When working in teams, it is nice to be able to look at code that is in the same format across the entire application.

  - Prettier: https://github.com/prettier/prettier

*In our project we use it and there is already a config for the rules, you just need to install the plugin, and you are free to go.

<br/>

## Todo

`TODO` annotations help you quickly find things that need to be fixed/implemented.

  - Use `// TODO:` to annotate solutions that need to be implemented.
  - It is best to write code that doesn't need `TODO` annotations, but sometimes it is unavoidable.

<br/>

## Line Length -
  - Lines must not be longer than 180.
  - When a statement runs over 180 lines, it should be broken up, ideally after a comma or operator.

* In our project it's configured in the prettier already.

<br/>

## Variable and Function
* Use `camelCase` for variable and function names

> Reason: Conventional JavaScript

**Bad**
```ts
var FooVar;
function BarFunc() { }
```
**Good**
```ts
var fooVar;
function barFunc() { }
```

<br/>

## Class
* Use `PascalCase` for class names.

> Reason: This is actually fairly conventional in standard JavaScript.

**Bad**
```ts
class foo { }
```
**Good**
```ts
class Foo { }
```
* Use `camelCase` of class members and methods

> Reason: Naturally follows from variable and function naming convention.

**Bad**
```ts
class Foo {
    Bar: number;
    Baz() { }
}
```
**Good**
```ts
class Foo {
    bar: number;
    baz() { }
}
```

<br/>

## Interface

* Use `PascalCase` for name.

> Reason: Similar to class

* Use `camelCase` for members.

> Reason: Similar to class

* **Don't** prefix with `I`

> Reason: Unconventional. `lib.d.ts` defines important interfaces without an `I` (e.g. Window, Document etc).

**Bad**
```ts
interface IFoo {
}
```
**Good**
```ts
interface Foo {
}
```

<br/>

## Type

* Use `PascalCase` for name.

> Reason: Similar to class

* Use `camelCase` for members.

> Reason: Similar to class

<br/>

## Namespace

* Use `PascalCase` for names

> Reason: Convention followed by the TypeScript team. Namespaces are effectively just a class with static members. Class names are `PascalCase` => Namespace names are `PascalCase`

**Bad**
```ts
namespace foo {
}
```
**Good**
```ts
namespace Foo {
}
```

<br/>

## Enum

* Use `PascalCase` for enum names

> Reason: Similar to Class. Is a Type.

**Bad**
```ts
enum color {
 RED,
 BLUE
}
```
**Good**
```ts
enum Color {
  RED = 'RED',
  BLUE = 'BLUE'
}
```

<br/>

* Use `PascalCase` for enum member

> Reason: Convention followed by TypeScript team i.e. the language creators e.g `SyntaxKind.StringLiteral`. Also helps with translation (code generation) of other languages into TypeScript.

**Bad**
```ts
enum Color {
    red
}
```
**Good**
```ts
enum Color {
    Red
}
```

<br/>

## Null vs. Undefined

* Prefer not to use either for explicit unavailability

> Reason: these values are commonly used to keep a consistent structure between values. In TypeScript you use *types* to denote the structure

**Bad**
```ts
let foo = { x: 123, y: undefined };
```
**Good**
```ts
let foo: { x: number, y?: number } = { x:123 };
```

* Use `null` where it's a part of the API or conventional

> Reason: It is conventional in Node.js e.g. `error` is `null` for NodeBack style callbacks.

**Bad**
```ts
cb(undefined)
```
**Good**
```ts
cb(null)
```

* Use *truthy* check for **objects** being `null` or `undefined`

**Bad**
```ts
if (error === null)
```
**Good**
```ts
if (error)
```

* Use `== null` / `!= null` (not `===` / `!==`) to check for `null` / `undefined` on primitives as it works for both `null`/`undefined` but not other falsy values (like `''`, `0`, `false`) e.g.

**Bad**
```ts
if (error !== null) // does not rule out undefined
```
**Good**
```ts
if (error != null) // rules out both null and undefined
```

<br/>

## Quotes

* Prefer single quotes (`'`) unless escaping.

> Reason: More JavaScript teams do this (e.g. [airbnb](https://github.com/airbnb/javascript), [standard](https://github.com/feross/standard), [npm](https://github.com/npm/npm), [node](https://github.com/nodejs/node), [google/angular](https://github.com/angular/angular/), [facebook/react](https://github.com/facebook/react)). It's easier to type (no shift needed on most keyboards). [Prettier team recommends single quotes as well](https://github.com/prettier/prettier/issues/1105)

Combine strings like this:

```
const s1 = 'David';
const summary = `${s1} walk`;
```

<br/>

## Spaces

* Use `2` spaces. Not tabs.

> Reason: More JavaScript teams do this (e.g. [airbnb](https://github.com/airbnb/javascript), [idiomatic](https://github.com/rwaldron/idiomatic.js), [standard](https://github.com/feross/standard), [npm](https://github.com/npm/npm), [node](https://github.com/nodejs/node), [google/angular](https://github.com/angular/angular/), [facebook/react](https://github.com/facebook/react)). The TypeScript/VSCode teams use 4 spaces but are definitely the exception in the ecosystem.

<br/>

## Semicolons

* Use semicolons.

> Reasons: Explicit semicolons helps language formatting tools give consistent results. Missing ASI (automatic semicolon insertion) can trip new devs e.g. `foo() \n (function(){})` will be a single statement (not two). TC39 [warning on this as well](https://github.com/tc39/ecma262/pull/1062). Example teams: [airbnb](https://github.com/airbnb/javascript), [idiomatic](https://github.com/rwaldron/idiomatic.js), [google/angular](https://github.com/angular/angular/), [facebook/react](https://github.com/facebook/react), [Microsoft/TypeScript](https://github.com/Microsoft/TypeScript/).

<br/>

## Array

* Annotate arrays as `foos: Foo[]` instead of `foos: Array<Foo>`.

> Reasons: It's easier to read. It's used by the TypeScript team. Makes easier to know something is an array as the mind is trained to detect `[]`.

<br/>

## Filename
Name files with .tsx need to be `CamelCase`. E.g. `Accordion.tsx`, `MyControl.tsx`,
Name files with .ts need to be `camelCase`. E.g.  `utils.ts`, `map.ts` etc.

> Reason: Conventional across many JS teams.

<br/>

## type vs. interface

* Use `type` when you need a union or intersection:

```
type Props = DeviceProps & DispatchProps & NavigationProps<{}>

```
* Use `interface`  called **Props** if it doesn't export 

```
interface Props {
  foo: string;
}

const SomeComponent = ({ foo }: Props ): React.ReactElement => {
```

<br/>

## Reasonable name for parameters

* Prefer that parameter name will be long but understood, then short and without meaning.

 **Bad**
```ts

const fN = "blala";
let j;
for(j=0;j<10;j++)

```
**Good**
```ts

const firstName = "blala";
let childCounter;
for(childCounter=0;childCounter<10;childCounter++)

```

<br/>

## Return function type

* Es lint rule- return function type for readability.

 **Bad**
```ts

const getPartOfDay = () => {... return "morning"}

```
**Good**
```ts

const getPartOfDay = (): **string** => {... return "morning"}

```

End



