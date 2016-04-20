http://www.javaworld.com/article/2075239/java-platform/java-101--object-oriented-language-basics--part-2--fields-and-methods.html

Configuring IntelliJ with Google Style guide.

Step-by-step guide
Go to /Users/<username>/Library/Preferences/Idea<version>/ (example /Users/rjivan/Library/Preferences/IdeaIC14)
Create directory codestyles if it isn't present
Download the file intellij-java-google-style.xml from https://github.com/google/styleguide to this directory
Restart IntelliJ
To set it up as a global default for all new projects go to File->Other Settings->Default Settings->Editor->Code Style->Java. Select GoogleStyle and click Apply.
To configure GoogleStyle as the default for your current projects go to IntellJ Idea->Preferences->Editor->Code Style->Java and select GoogleStyle
Walxrtx sonar rules trigger a warning on the XML indentation of 4. Please change that by going to Code Style->XML and updating the Tab size and Indent to 2.
