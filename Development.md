## Introduction

MultiWorld has its own API which allows you to add your own generators or to override methods

GitHub: https://github.com/Dev7ex/MultiWorld
Discord: https://discord.gg/tBtzYp9cP

## Project Setup

```markup
	<repositories>
		<repository>
		    <id>jitpack.io</id>
		    <url>https://jitpack.io</url>
		</repository>
	</repositories>
```

```markup
	<dependency>
	    <groupId>com.github.jitpack</groupId>
	    <artifactId>example</artifactId>
	    <version>1.1</version>
	</dependency>
```

## First steps

Example Plugin.yml

> api-version: 1.16  
author: yourName  
database: false  
depend: [MultiWorld]  
description: ${project.description}  
load: POSTWORLD  
loadbefore: [ ]  
main: your.plugin.main  
name: MyWorldPlugin  
prefix: MyWorldPlugin  
softdepend: []  
version: ${project.version}  
website:

Create Main Class
```markup
public class MyWorldPlugin extends JavaPlugin {

    private MultiWorldBukkitApi multiWorldApi;

    @Override
    public void onEnable() {
        if (super.getServer().getPluginManager().isPluginEnabled("MultiWorld")) {
            this.multiWorldApi = (MultiWorldBukkitApi) MultiWorldApiProvider.getMultiWorldApi();
        }
    }

    @Override
    public void onDisable() {

    }

    public static MyWorldPlugin getInstance() {
        return JavaPlugin.getPlugin(MyWorldPlugin.class);
    }

}
```

