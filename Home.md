# Welcome To Ask-Sdk-Jsx-For-Apl

## Introduction

* This project **ask-sdk-jsx-for-apl** is a React-based APL templating framework that allows developers to define APL document within the code. By using the React-style JSX/TSX file format, developers can include Vesper components as XML-style definition for the APL and shorten the APL definition code length, making the development more manageable.

### Why should you use Ask-Sdk-Jsx-For-Apl?

* Ask-Sdk-Jsx-For-Apl has many benefits over standard JSON-based APL templates, such as the following aspects.


#### 1. Code-First Approach

* Ask-Sdk-Jsx-For-Apl uses React-based components to define each APL document. By using JSX files to include XML-based APL document declaration and defining the document in an encapsulated React component, skill developers can simply import and include the component into the response as a natural Javascript/Typescript code. 


#### 2. Dynamic APL Response

* By leveraging React's component render lifecycle, ask-sdk-jsx-for-apl can dynamically change the custom component's behaviour and minimize the returned APL document size.

* For example, suppose a chess game skill is developed using APL. In traditional JSON-based APL definition, the positions and padding for each board slot must be defined most likely in datasource section and each piece will need to refer to the spacing definition in the datasource. With ask-sdk-jsx-for-apl, the complexity is reduced since the spacing calculation is done on the Lambda, freeing up the APL document for more details.


#### 3. Readability, Reusability and Reliability

* In the traditional JSON-based APL, a reuse of components can get complicated. Without use of layouts, multiple copies of same structure can exist and code change management can get very complex. With ask-sdk-jsx-for-apl, however, the reusability issue is resolved by simply creating new instances of a defined component class, making changes very fast and reliable.


#### 4. IDE Auto-completion Ability

* IDEs like Visual Studio code or IntelliJ IDEA provides auto-completion feature since ask-sdk-jsx-for-apl provides APL React components with the relevant properties. 

### Which APL Components does Ask-Sdk-Jsx-For-Apl provide?

* Primitive APL Components: [Container](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-container.html), [Frame](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-frame.html), [Image](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-image.html), [Pager](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-pager.html), [ScrollView](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-scrollview.html), [Sequence](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-sequence.html), [Text](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-text.html), [TouchWrapper](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-touchwrapper.html), [VectorGraphic](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-vectorgraphic.html), [Video](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-video.html)
> Note: Ask-Sdk-Jsx-For-Apl provides APL 1.3 features.

* APL Commands: [AnimateItem](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-standard-commands.html#animate_item_command), [AutoPage](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-standard-commands.html#autopage-command), [ClearFocus](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-standard-commands.html#clear_focus_command), [ControlMedia](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-commands-media.html#controlmedia),[PlayMedia](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-commands-media.html#playmedia), [Finish](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-standard-commands.html#finish_command), [Idle](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-standard-commands.html#idle-command), [OpenURL](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-standard-commands.html#open_url_command), [Parallel](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-standard-commands.html#parallel-command), [Scroll](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-standard-commands.html#scroll-command), [ScrollToComponent](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-standard-commands.html#scroll_to_component_command), [ScrollToIndex](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-standard-commands.html#scrolltoindex-command), [Select](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-standard-commands.html#select_command), [SendEvent](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-standard-commands.html#sendevent-command), [Sequential](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-standard-commands.html#sequential-command), [SetFocus](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-standard-commands.html#set_focus_command), [SetPage](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-standard-commands.html#setpage-command), [SetState](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-standard-commands.html#setstate-command), [SetValue](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-standard-commands.html#setvalue-command), [SpeakItem](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-standard-commands.html#speakitem-command), [SpeakList](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-standard-commands.html#speaklist-command)
> Note: Because commands are not React Components but defined interfaces, to utilize APL Commands fully using typescript is recommended.

* ARL Components (Responsive): [AlexaBackground](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-alexa-background-layout.html), [AlexaButton](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-alexa-button-layout.html), [AlexaDivider](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-alexa-divider-layout.html), [AlexaFooter](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-alexa-footer-layout.html), [AlexaHeader](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-alexa-header-layout.html), [AlexaIconButton](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-alexa-icon-button-layout.html), [AlexaImage](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-alexa-image-layout.html), [AlexaImageListItem](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-alexa-image-list-item-layout.html), [AlexaOrdinal](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-alexa-ordinal-layout.html), [AlexaPageCounter](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-alexa-page-counter-layout.html), [AlexaRating](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-alexa-rating-layout.html), [AlexaTextListItem](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-alexa-text-list-item-layout.html), [AlexaTransportControls](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-transport-controls-layout.html), [AlexaHeadline](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-alexa-headline-layout.html), [AlexaImageList](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-alexa-image-list-layout.html), [AlexaLists](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-alexa-lists-layout.html), [AlexaPaginatedList](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-alexa-paginated-list-layout.html), [AlexaTextList](https://developer.amazon.com/en-US/docs/alexa/alexa-presentation-language/apl-alexa-text-list-layout.html)

> Note: Ask-Sdk-Jsx-For-Apl provides alexa-layouts-1.1.0.

### Skill Samples

* [Fruit Nutrition Facts](https://github.com/alexa-labs/skill-sample-jsx-for-apl-fruit-nutrition-facts) - A skill sample that demonstrates the usage of multiple React Components for listing a predefined fruits data and showing the nutrition facts for the selected one.