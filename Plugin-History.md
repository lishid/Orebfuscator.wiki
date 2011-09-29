Many people have pointed out that this plugin is just copy of TyrOvC's Ore To Client(OTC) Obfuscation
Here's a few problems with OTC that led me to make this project.

1. Spout non compatible: Although it says spout compatible, it is not updated for latest CraftBukkit
My plugin can both run on Spout or without Spout

2. Modify CraftBukkit.jar: Not a good idea
My plugin took the Spout way and use extensive overriding to replace methods in CraftBukkit.
This result in YOU not needing to modify CraftBukkit every time.

3. CPU intensive: OTC used a lot of CPU and sometimes cause lag
My plugin is a complete self-written new algorithm that I have optimized (not fully yet)

4. Config wasn't working: I have experienced config problems in many occasions
My plugin is using the newest Configuration provided by Bukkit, very easy to use.

5. Engine modes are a mess: Some engine modes have more layers than others, etc
My plugin have 2 simple engine modes for now, all the other variables are put in the config to be customizable

6. Disable for Ops doesnt work: It doesnt work
My plugin has a permissions based and an OP based Obfuscation disabling mechanism

7. Closed source: I wanted to propose a few changes and some help in coding.
My plugin is hosted on Github, anyone can contribute!
Open-Source = instant win!