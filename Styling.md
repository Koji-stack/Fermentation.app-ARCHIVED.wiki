# Guide to styling component within Fermentation.app

## Styled-Component

Description: A little guide that can be used as a reference to style the component. It's half-half documentation and good practice.

## Global Styles

All of the global styles, used everywhere in the app are centralized in the 'library/res/theme.js' file. For now, in Pre-Alpha we will use only one theme for the development of the app, so we will only use one main object that contains all the global styles (font, color, background...) called `theme`.

The `theme` content is distributed to the whole app through the `<ThemeProvider>` component that wraps up the other higher up component (Navigation and generally the whole App).

 

```jsx
...
import styled, {ThemeProvider} from 'styled-components/native';
import theme from 'res/theme.js';
...

const App = () => {
  return (
    <ThemeProvider theme={theme}>
      <NavigationContainer>
				...
      </NavigationContainer>
    </ThemeProvider>
  );
};

...
```

To use the `theme` content within any Styled Component we use props. We define an attribute within the `theme.js` (see below `main` for example for the main color) we then use this attribute within a Styled Component by using the `props.theme.main` method and a callback function.

```jsx
// res/theme.js file
const theme = {
  main: 'mediumseagreen',
};
export default theme;

// formikinput/HeaderTextInput.js
const StyledHeaderInput = styled.TextInput`
  color: ${(props) => props.theme.main};
`;
```

## Component Specific Styles

According to the [Styled Component documentation](https://www.notion.so/Styled-Components-cb6e9c98dd8e48c3a3a0502fa3a6d8fe), to style our App we create custom components that inherit from regular React Native component or custom components. For example to create a custom Styled View we proceed like this :

```jsx
const Container = styled.View`
  color: ${(props) => props.theme.main};
`;
```

First we declare a const which in turn inherit a chosen component (using this syntax : `styled.nameofcomponent`). Then we define the CSS stylesheet.

React Native works with component that assemble like bricks in order to render an App. On top of that, some component are mandatory for other to start working : the `<Text>` component that will render a string has to be embedded in a `<View>` component. In many ways, it is close to html programming : a `<View>` is a `<div>`, a `<TextInput>` is a kind of `<input>`.

The general approach of programming here relies on the creation of a library of component tailored for the App's needs. So we need to style each component individually using props sent by the theme provider to harmonize colors, fonts and size. 

Below is a simple example of how to proceed with a custom component. It's a sub-header component, but it represents quite simply how all of the other component will work.

We have the import part, where we import libraries needed for this component to work. It can be external libraries, react-native component or simply custom components or files.

Then comes the component in itself always starting as an arrow function taking in props sent by parent component. Here it is a very simple function that doesn't manipulate any State. It simply renders two components : 

- `<ContainerSubheader>` : inherits from a `<View>` component, in html we would say it's a div
- `<StyledSubheader>` : inherits from a `<Text>` component and renders the prop that we sent in.

Then we have the styling section. We find again the `<ContainerSubheader>` and `<StyledSubheader>`. Notice the organization : we start by defining the higher component, and then we define each child, defining the lowest component last.

Then we export the whole component.

```jsx
import React from 'react';
import styled from 'styled-components';

const Subheader = (props) => (
  <ContainerSubheader>
    <StyledSubheader>{props.subheader}</StyledSubheader>
  </ContainerSubheader>
);

const ContainerSubheader = styled.View`
  margin-left: auto;
  margin-right: auto;
  border-color: black;
`;

const StyledSubheader = styled.Text`
  color: ${(props) => props.theme.main};
  font-size: 20px;
`;

export default Subheader;
```