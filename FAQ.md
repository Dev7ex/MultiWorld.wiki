## Frequently Asked Questions

### Question 1: How can I create a new world?
**Answer:**  
To create a new world, use the command `/world create <Name> <Environment> <-g, -s, -t> <Generator | Seed | Type>`. Make sure to specify the correct `Environment` type (NORMAL, NETHER, END), and optionally add Generator, Seed, or Type options.  
Example: `/world create MyNewWorld NORMAL -s 1234567890`.

---

### Question 2: How do I import an existing world?
**Answer:**  
Use the command `/world import <Name> <Environment> <-g, -t> <Generator | WorldType>` to import an existing world. You can add options like NORMAL or FLAT for WorldType, as well as specific Generators.  
Example: `/world import ExistingWorld NORMAL -t NORMAL`.

---

### Question 3: How can I set permissions for world commands?
**Answer:**  
To set permissions, assign the necessary permissions for each command. For example, to allow the `/world create` command, grant the permission `multiworld.command.world.create` to the desired player or group. This can typically be done using a permissions manager plugin, such as MultiPerms.

---

### Question 4: How can I backup a specific world?
**Answer:**  
To create a backup, use the command `/world backup <WorldName>`. This will generate a backup of the specified world, which can later be restored if needed.  
Example: `/world backup AdventureWorld`.

---

### Question 5: What should I do if a world fails to load?
**Answer:**  
If a world fails to load, check if the world files are intact and ensure that the world folder is correctly placed in the server's world directory. You can also try re-importing the world with `/world import <Name> <Environment>` if needed.
