# Update
## September 2 2024
- HTML and CSS redundancy has been fixed. Currently working on task CSS and application testing.
# Current issues
## August 27 2024
- index-template.html uses too many divs, and the use of ids/classes is overwhelming and confusing. There are too many of them, and there's no consistency to how they're used.
- style.css has a lot of repeated rules, but attempts to refactor them/make them more general have resulted in too many classes and no idea on where and how to use them. File is too big and confusing.
- Scripts will likely become confusing to keep track of, unless I test them beforehand. Problem is, I'm not familiar with Jest.

### Fixes
- Create separate css files, each one tailored specifically to a certain section of the website. While this will result in redundancy, this will make it easier to stay focused.
- Global styling - such as colours, font styles, animations - will be placed in its own sheet. This sheet will be read before all other sheets to prevent breaking.
- We will use webpack and multiple entry points to achieve this.
- As for testing, all app development will be put on hold until the app and model are both tested and established. For the purposes of this website, the app will refer to the parts the user interacts with/processes the user's input, while the model is the internal representation of the tasks, projects, etc.