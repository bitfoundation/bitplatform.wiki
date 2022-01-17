\*\*\*Bit Blazor Style Guides\*\*\*

\- \*\*Multiple Design Systems\*\*

 Since one of our goals is to support multiple design systems, we should follow some guidelines to meet that goal in the future easily. So, we should create separate .scss files for each component based on the target design system (for now, we only support Fluent design system)

\- \*\*Root class name for each component\*\*

 Every component has a unique root class name. This unique name should start with “bit” and be as simple as possible. For example, the root class name of the button component is “bit-btn” or the root class name of the message bar component is “bit-msg-bar”.

\- \*\*The .scss file name convention for each component\*\*

 The name of .scss files of each component must specify for which design system it is created. For example, if the component’s root class name is “bit-btn”, the .scss file for the fluent design system should be “bit-btn.fluent.scss” and for material design system, it should be “bit-btn.material.scss”.

\- \*\*Common style files\*\*

 There are some .scss files in which we have declared some variables such as fluent color palette or some functions such as px to rem converter. We should import these files at the beginning of each .scss file of components first and foremost.

\- \*\*Inception rule\*\*

 Using SASS preprocessor, we can nest CSS selectors as much as we want, but nesting more than 3 levels deep is a bad practice and makes the component customization hard. The consequence of this bad practice is the bad user experience!

 To avoid this bad experience, we should prevent nesting CSS selectors except in specific situations and instead, define proper class names for HTML elements.

 Notice: Do not style the elements using id selectors.

\- \*\*The “important!”\*\*

 One of the worst practices while writing CSS codes is to use the “!important”.  Similar to the previous section, using “!important” makes the component customization hard and the consequence of this bad practice is the bad user experience, so prevent using it!

\- \*\*The rem unit\*\*

 There are some benefits in using rem instead of px. So using the rem() function, convert each value from px to rem. For example, you can set the font size of an element to 12px just like this: “font-size: rem(12px);”.

 If a value is equal to 0, we don’t need to with its unit. For example: “margin: 0 rem(8px);”.

\- \*\*Strings\*\*

 Use single-quoted strings in url() function or while importing .scss files.

\- \*\*Color variables\*\*

 There is a file in which the required fluent colors are declared as variables. Use the corresponding variable of each color instead of using its HEX format. Also, if you need a color that is not declared as a variable, find the suitable fluent name of the color and declare a new variable.

\- \*\*CSS animations\*\*

 We may need to define some @keyframe to add animations to HTML elements. Add animations at the end of all styles in .scss files if needed.