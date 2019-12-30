Welcome to the Themelio documentation. This aims to introduce you to the ideas behind Themelio, as well as how to write safe and effective code with this setup.

As you might already see, Themelio makes some very large assumptions about your environment. Quite possibly the easiest example of this is going to be your `src/main/resources/fabric.mod.json`. This files depends on quite a large amount of properties which are given through the `processResources` task from the `build.gradle`. Not being able to follow this convention will lead to frustration, so it's much easier to understand where and why these conventions exist, as well as how to work with them.

## Why?

This is probably a question that is in most of, if not all peoples minds at the moment. Why? Why bother with this incredibly strict convention, and just let me write my mod. The main reason, apart from it being conventional, is that it makes it easier to uphold some kind of standard. Of course, I'm not a fabric developer, and I don't want to be one. I'm not some beacon of standards and rules, that the other developers must conform to. The reason Themelio exists, and why I wouldn't have just created a pull request to [fabric-example-mod](https://github.com/FabricMC/fabric-example-mod) is very largely because of this. I think this is a clean and easy standard to follow, you're free to disagree, and if you do want to discuss further, or even change it, don't hesitate to create an issue or even a pull request with the intended changes, however I feel this standard is easy enough to follow, and creates a reliable structure for other automated applications. Furthermore, it also introduces a neatness concept, and keeps the generated code structured and organized.

## Modifications

Since the standard is so strict, it's obvious that navigating it at first might pose a challenge, however it really isn't that dangerous at all. The only three properties that are dangerous to change without understanding what they do are `mod_author`, `mod_group` and `mod_name` from your `gradle.properties` file. These three properties fundamentally require a full refactor of your files and even some folders in order to function. Do not fear, these are super quick fixes, and can be done in moments through your IDE.

`mod_author` will change the author within your `src/main/resources/fabric.mod.json`, as well as the URLs for your contact information. Be wary of how you choose to change these. Technically this is **NOT** a breaking change, but it leaves possibly incorrect or invalid information in the file, so it warrants a disclaimer here.

`mod_group` will change the package where your code exists, so simply refactoring your `src/main/java` package will be enough. Your IDE *should* be able to easily transition all of your code to the new package.

`mod_name` will change the identity of your mod, and is by far the biggest change to make. The files affected by changing this will be your `src/main/resources/mixins.${id}.json`, your mod assets at `src/main/resources/assets/${id}`, and your source package in `src/main/java`. All of these will need to be changed accordingly.

Apart from the previous properties, anything else can be changed very easily and leave no significant impact on your environment, nor will they silently break.