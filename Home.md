# Introduction
DiscordUtils is a library that helps you create discord bots using the API wrapper [JDA](https://github.com/discord-jda/JDA).
It is split into multiple modules that you can enable and then start using. 
The basic setup looks like this:

```java
public class MyMainClass {
	public final DiscordUtils discordUtils;
	public final JDA jda;

	public static void main(String[] args) {
		new MyMainClass(args[0]);
	}

	public MyMainClass(String token) {
		discordUtils = new DiscordUtils(this, 
			JDABuilder.createDefault(token)
			//Further configure your JDABuilder
		);
		
		jda = discordUtils.build();
	}
}
```
You can then start registering modules that can be used later in your code.

# Installation
This project is not published in any repository directly. Instead, you can use [jitpack](https://jitpack.io).
Example using maven:
```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>com.github.MineKingBot</groupId>
        <artifactId>DiscordUtils</artifactId>
        <version>VERSION</version>
    </dependency>
</dependencies>
```
Replace **VERSION** with the latest commit hash.

# Documentation
Currently, only the CommandManager module has a wiki page and also javadoc is missing for a lot of classes at the moment.
These missing documentations will be added in the future. 
If you want to use them now, you can either look at the source code to get a rough understanding of how these features work or open a discussion on GitHub to ask the developer about your problem. 