Welcome to the DevcampPortfolio wiki!

#### Table of Contents  
[1. Project Structure](#project-structure)<br>
[1.1 CoffeeScript Folder Structure](#coffeescript-folder-structure)<br>
[1.1.1 API Folder](#api-folder)<br>
[1.1.2 UI Folder](#ui-folder)<br>
[1.1.3 Main Folder](#main-folder)<br>
[1.1.4 File Name Convention](#file-name)<br>
[1.1.5 Class Name Convention](#class-name)<br>
[1.1.6 Method Name Convention](#method-name)<br>
[1.2. Stylesheet Folder Structure](#stylesheet-folder-structure)<br>
[1.3. SCSS style guide and convention for VOF](#style-guide-scss)
  
<a name="project-structure"/>

### 1. Project Structure

The new design tagged `design-v2` is structured slightly differently from the old design. In the new design, the structure of the front-end which includes CoffeeScript and stylesheets(SCSS) is arranged in a certain way as to make them easily accessible, increase readability and reusability. 

<a name="coffeescript-folder-structure" />

#### 1.1 CoffeeScript Folder Structure

In the old VOF design, all CoffeeScript code for a particular task was written in a single file which was bulky, not well structure out and not scalable. We created functions that can not be reused in another CoffeeScript file except it is tied to a global object, but in the new design, we are creating classes with modular methods that can be called where needed in the entire application. All method obeys the Single Responsibility Principle(SRP), that means that method should be carrying out a single task. The folder structure of the CoffeeScript is broken into three parts:
1. The API folder
2. The UI folder
3. The Main folder 

<a name="api-folder" />

#### 1.1.1 API Folder

The API folder should contain files that make Ajax calls. The response should be returned. UI logic is not done in here. At the latter part of this wiki, the file name convention and snippet code will be shown to give better context as to what is expected.

<a name="ui-folder" />

#### 1.1.2 UI Folder

The UI folder should contain files that show DOM manipulation and the manipulation of the data gotten from the response. Like earlier, snippet code will be displayed to give better context.

<a name="main-folder" />

#### 1.1.3 Main Folder

The Main folder should contain files that create instances of the UI and API classes.
The instance of these classes should reference the method in the UI or API class in a method called `start`
The start method is called in the main coffee script file e.g index.coffee


<a name="file-name" />

#### 1.1.4. File Name Convention
File names in the new design of VOF should be descriptive and should reflect the folder in which they are in. 
1. Files in the Main Folder are named as `filename_app.coffee`.
2. Files in the UI Folder are named as `filename_ui.coffee`.
3. Files in the API Folder are named as `filename_api.coffee`.

This naming convention should not affect the usual convention of giving the main coffee script same name as the controller, model, and view.(e.g an `index controller` uses `index.coffee` file).

<a name="class-name" />

#### 1.1.5. Class Name Convention
Class names in the new design of VOF reflect the folder in which it resides and the activity the class will be performing.
Class names in the main folder are in the format `ClassName.APP` e.g `Header.APP`
Class names in the UI folder are in the format `ClassName.UI` e.g `Header.UI`
Class names in the API folder are in the format `ClassName.API` e.g `Header.API`

<a name="method-name" />

### 1.1.6. Method Name Convention
Method names in the new design of VOF are verbs not nouns for instance, `toggleDropdown` not 
```diff 
- togglingDropdown or Dropdown
``` 
<a name="stylesheet-folder-structure" />
