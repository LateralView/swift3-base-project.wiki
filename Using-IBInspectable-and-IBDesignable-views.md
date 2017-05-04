This document contains a few notes regarding the user of IBInspectable and IBDesignable properties.

**IBInspectable** properties are those that can be modified using Xcode's interface builder. They provide appropriate controls to set enumerations, numbers, strings and colors. They are handy to expose properties such as border colors or stroke types. We recommend their usage.

**IBDesignable** properties are those that are rendered within Interface Builder. They provided a good representation of how the view is going to look like in real time. To do so, the development environment must compile the related code files, causing a performance hit. Due to this issue and the fact that current versions of Xcode sometimes crash when managing large storyboard files with multiple IBDesignable views, we're obliged to discourage their use.
