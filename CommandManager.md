The CommandManager modules is the main part of this library. 
It can be used to simplify the process of application command registration and handling.
To give you access to some of your own data in each command execution, you have to register a `ContextCreator` that will create a Context based on the InteractionEvent.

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
		).useCommandManager(
			new ContextCreator<>(MyContext.class, event -> new MyContext(this, event), manager -> {
				//register commands
			})
		);
		
		jda = discordUtils.build();
	}
}

public class MyContext extends ContextBase {
	public final MyMainClass bot;
	public final IReplyCallback event;
	public final Guild guild;
	public final Member member;
	public final UserSnowflake user;
	public final DiscordLocale locale;

	public MyContext(MyMainClass bot, GenericInteractionCreateEvent event) {
		this.bot = bot;

		if(event instanceof IReplyCallback callback) {
			this.event = callback;
		}

		this.guild = event.getGuild();
		this.member = event.getMember();
		this.user = event.getUser();
		this.locale = event.getUserLocale();
	}
}
```

There are two ways of handling and registration of commands: Annotated and Inherited. 
Both ways will now be explained in detail.

# Annotated
Annotation-based commands are the recommended way of command handling. 
This is because of the higher readability of the resulting code.
Because of this, the annotation-based framework is more worked out as well.
Here is a basic "echo" example:

```java
import de.mineking.discord.commands.annotated.ApplicationCommand;
import de.mineking.discord.commands.annotated.ApplicationCommandMethod;
import de.mineking.discord.commands.annotated.CommandConstructor;
import de.mineking.discord.commands.annotated.WhenFinished;
import de.mineking.discord.commands.annotated.option.Option;
import net.dv8tion.jda.api.events.interaction.command.SlashCommandInteractionEvent;

public class MyMainClass {
	public final DiscordUtils discordUtils;

	public static void main(String[] args) {
		new MyMainClass(args[0]);
	}

	public MyMainClass(String token) {
		discordUtils = new DiscordUtils(this,
				JDABuilder.createDefault(token)
				//Further configure your JDABuilder
		).useCommandManager(
				new ContextCreator<>(MyContext.class, event -> new MyContext(this, event), manager -> {
					manager.registerCommand(EchoCommand.class);
				})
		);
	}
}

@ApplicationCommand(name = "echo")
public class EchoCommand {
	@WhenFinished
	public void initialize(DiscordUtils manager, CommandManager cmdMan) {
		//Methods with the @WhenFinished annotation are called after the command initialization has finished. This means that in the method you can be sure that all subcommands are already registered as well.
		//If you specify parameters of the types DiscordUtils or CommandManager, these will have to corresponding values.
		//If you don't need these parameters, you also don't have to specify them
	}

	@ApplicationCommandMethod
	public void performCommand(MyContext context, SlashCommandInteractionEvent event, @Option String arg) {
		//The method with the @ApplicationCommandMethod annotation will be executed on command interaction.
		// This method may have these parameters:
		// - MyContext: The custom context you specified using the ContextCreator
		// - SlashCommandInteractionEvent: The event of the command execution. If your command is not of the type "slash", you have to use the corresponding event type
		// - custom options: All other parameters with the @Option annotation will be registered as options and will get their values from the command interaction. You can configure the option using annotation parameters. 
		event.reply(arg).setEphemeral(true).queue();
	}
}
```
You can configure your custom options further by specifying the corresponding annotation parameters.
By default, options are required, but you can use the `required` parameter to change this behavior.
Options get their type from the method parameter type.
Keep in mind tho, that when using non-required options with primitive types, you have to use the wrapper classes to ensure that they are nullable!
Their name is the parameter name as well by default, you have to make sure that you specify the `-parameters` compiler parameter when compiling tho.
Otherwise, you have to manually give options their names by specifying the `name` annotation parameter.

## Subcommands
If you want to create sub-commands, you can simply declare nested class inside your root command class (they have to be static!). 
All nested classed with the @ApplicationCommand annotation will automatically be treated as subcommands.
You do not have to register them!
If you don't want to use nested classes, you can also use the `subcommands` annotation parameter in your parent commands @ApplicationCommand annotation.

When a subcommands has subcommands itself (using the same two concepts as explained above), it will automatically become a subcommands group. 

## Permissions
You might want to restrict certain commands to only some users. 
To do so, you have to declare a field of the type `CommandPermission` in your class. 
If you don't specify any CommandPermission, the one of the parent command will be used. 
If still no `CommandPermission` was found, everyone will be able to use this command.
Here is an example implementation:

```java
public enum MyCommandPermission implements CommandPermission {
	MODERATOR() {
		@Override
		public boolean isPermitted(CommandManager<?> manager, GenericInteractionCreateEvent event) {
			//Check for moderator role
		}
	},
	DJ() {
		@Override
		public boolean isPermitted(CommandManager<?> manager, GenericInteractionCreateEvent event) {
			//Check for dj role
		}
	},
	ADMIN() {
		@Override
		public boolean isPermitted(CommandManager<?> manager, GenericInteractionCreateEvent event) {
			return event.getMember().hasPermission(Pemrission.ADMINISTRATOR);
		}
	};

	@Override
	public void handleUnpermitted(CommandManager<?> manager, GenericCommandInteractionEvent event) {
		//Tell the user that they are not allowed to use this command
	}
}
```

## Multi-Command Classes
You can also declare multiple commands inside a single class. 
This class will then become a kind of context for these commands. 
Methods with the @ApplicationCommand annotation will become commands then.
You can **NOT** use subcommands in this setup!

```java
public class MyMainClass {
	public final DiscordUtils discordUtils;

	public static void main(String[] args) {
		new MyMainClass(args[0]);
	}

	public MyMainClass(String token) {
		discordUtils = new DiscordUtils(this,
			JDABuilder.createDefault(token)
			//Further configure your JDABuilder
		).useCommandManager(
			new ContextCreator<>(MyContext.class, event -> new MyContext(this, event), manager -> {
				manager.registerCommands(MyMainClass.class, ctx -> this);
			})
		);
	}

	@ApplicationCommand(name = "echo")
	public void echo(SlashCommandInteractionEvent event, @Option String arg) {
		event.reply(arg).setEphemeral(true).queue();
	}
}
```
This setup is particularly useful when you have some kind of context that a set of commands is dependent on. 
A popular example for this is music bots where the control commands like `skip`, `volume` etc. are all dependent of some kind of `PlayerController`.
In the example above we just returned `this` as the instance that will be used as context. 
In the music bot example you would declare your commands with the @ApplicationCommand annotation in a `PlayerController` class and register them like this:

```java
import de.mineking.discord.commands.exception.ExecutionTermination;

public class MyMainClass {
	public final DiscordUtils discordUtils;

	public static void main(String[] args) {
		new MyMainClass(args[0]);
	}

	public MyMainClass(String token) {
		discordUtils = new DiscordUtils(this,
			JDABuilder.createDefault(token)
			//Further configure your JDABuilder
		).useCommandManager(
			new ContextCreator<>(MyContext.class, event -> new MyContext(this, event), manager -> {
				manager.registerCommands(PlayerController.class, ctx -> {
					var playerController = null; //find the player controller using the information in the context parameter.

					if(playerController == null) {
						//Inform the user that no PlayerController was found. This happens if the user is not connected to a VoiceChannel, for example.
						throw new ExecutionTermination(); //When you throw this exception, the command will not actually be executed.
					}

					return playerController;
				});
			})
		);
	}
}

public class PlayerController {
	//This permission will be used for all commands
	public CommandPermisison permission = MyCommandPermission.DJ;
	
	@ApplicationCommand(name = "skip")
	public void skip() {
		//Your skip logic
	}

	@ApplicationCommand(name = "volume")
	public void setVolume(@Option(minValue = 1, maxValue = 100) int volume) {
		//Set volume
	}
}
```
The huge benefit of this is that the methods skip or volume do not need any parameters like `SlashCommandInterActionEvent` but instead only types you can simply create yourself. 
This means that you can easily use these methods from 
somewhere else without having to worry about how you can initialize a `SlashCommandInteractionEvent` with all its options yourself. 
If you want to respond to your command interactions in this setup, you have to add another parameter to your methods. 
To keep the external usability, you should not use the `SlashCommandInteractionEvent` but instead your context where 
you implement your own `reply` methods. 
With proper abstraction, you can then have a context implementation that is used by discord interactions and will call their reply method and a context for your other method accesses that will, for 
example, respond to HTTP REST API requests.

## Advanced options
You might be wondering how you can declare choices or autocomplete for options. Both can be configured using the corresponding annotation parameters. They both are of the type `String`.
Here is a basic example:

```java
import de.mineking.discord.commands.annotated.ApplicationCommand;
import de.mineking.discord.commands.annotated.ApplicationCommandMethod;
import de.mineking.discord.commands.annotated.option.Option;
import net.dv8tion.jda.api.events.interaction.command.CommandAutoCompleteInteractionEvent;

@ApplicationCommand(name = "test1")
public class ChoiceCommand {
	//Choices field
	public List<Choice> myChoices = Arrays.asList(
		new Choice("choice1"),
		new Choice("choice2"),
		new Choice("choice3")
	);

	@ApplicationCommandMethod
	public void performCommand(@Option(choices = "myChoices") String arg) {
		//Specify the name of the field with your choices in the choices annotation parameter
	}
}

@ApplicationCommand(name = "test2")
public class AutocompleteCommand {
	//Autocomplete method
	public void handleAutocomplete(MyContext context, CommandAutoCompleteInteractionEvent event) {
		event.replyChoice(event.getFocusedOption().getValue() + " - test", "test").queue();
	}
	
	@ApplicationCommandMethod
	public void performCommand(@Option(autocomplete = "handleAutocomplete") String arg) {
		//Specify the name of the autocomplete method in the autocomplete annotation parameter
	}
}
```
It might also happen that you need an option with the same configuration in multiple commands. Instead of having to write the same code each time, you can make use of external options:

```java
public class MyMainClass {
	public final DiscordUtils discordUtils;

	public static void main(String[] args) {
		new MyMainClass(args[0]);
	}

	public MyMainClass(String token) {
		discordUtils = new DiscordUtils(this,
			JDABuilder.createDefault(token)
			//Further configure your JDABuilder
		).useCommandManager(
			new ContextCreator<>(MyContext.class, event -> new MyContext(this, event), manager -> {
				manager.registerExternalOption(new MyExternalOption());
					
				manager.registerCommand(TestCommand1.class);
				manager.registerCommand(TestCommand2.class);
			})
		);
	}
}

@Option(autocomplete = "handleAutocomplete")
public class MyExternalOption {
	public void handleAutocomplete() {
		//You autocomplete code
	}
}

@ApplicationCommand(name = "test1")
public class TestCommand1 {
	@ApplicationCommandMethod
	public void performCommand(@ExternalOption(MyExternalOption.class) String arg) {
		
	}
}

@ApplicationCommand(name = "test2")
public class TestCommand2 {
	@ApplicationCommandMethod
	public void performCommand(@ExternalOption(MyExternalOption.class) String arg) {

	}
}
```
The last kind of option is custom options. These are useful if you have a custom class that can be used as an option and you don't want to do that conversion manually every time.
Here's a quick example:

```java
//Your option is represented as string in discord clients
@CustomOptionType(type = OptionType.STRING)
public class MyCustomOption {
	@CustomOptionCreator
	public static MyCustomOption fromEvent(GenericCommandInteractionEvent event, String name) {
		String value = event.getOption(name, OptionMapping::getAsString);

		//create your class from 'value'
	}
}

@ApplicationCommand(name = "test")
public class TestCommand {
	@ApplicationCommandMethod
	public void performCommand(@Option MyCustomOption arg) {
        //You can then simply use this class as option parameter
	}
}
```

# Inherited
Inherited command management is ideal when you need high extensibility. The basic concept is that your commands inherit from the `BaseCommand` class.
Here's a basic example:
```java
public class MyMainClass {
	public final DiscordUtils discordUtils;

	public static void main(String[] args) {
		new MyMainClass(args[0]);
	}

	public MyMainClass(String token) {
		discordUtils = new DiscordUtils(this,
			JDABuilder.createDefault(token)
			//Further configure your JDABuilder
		).useCommandManager(
			new ContextCreator<>(MyContext.class, event -> new MyContext(this, event), manager -> {
				manager.registerCommand("test", new TestCommand()); //Register command with name and instance
			})
		);
	}
}

public class TestCommand extends BaseCommand<MyContext> {
	public TestCommand() {
		addOption(new Option(OptionType.STRING, "test", "description"));
    }
	
	@Override
	public void performCommand(MyContext context, GenericCommandInteractionEvent event) {
		//Execute your command
    }
}
```

## Permissions
Like in the [annotated examples](https://github.com/MineKingBot/DiscordUtils/wiki/CommandManager#permissions) you can specify required permissions.
To do so in inherited commands, you can simply initialize the `permission` field in the constructor.

## Subcommands
To add subcommands, you can use the `addSubcommand` method. Just pass in the name and instance of your subcommand like when registering the root command itself.

## Autocomplete
To implement autocomplete, there is the `AutocompleteOption`. Simply create an instance of it and register it. 