## 🛍️ Smart_Store API guide. 

### Global Storage Note for Smart_Store
Global storage in Smart_Store enables centralized access, synchronization, and persistence of item data across multiple devices, users, or sessions. It ensures that tagged items, filters, and metadata are consistently available regardless of where or how the app is accessed.

### Key Features of Global Storage
- Centralized Database  
All items, tags, and filters are stored in a unified backend (e.g., cloud database like Firebase, MongoDB Atlas, or Supabase).
- Real-Time Sync  
Changes made on one device (e.g., adding or editing an item) are instantly reflected across all connected clients.
- User Authentication  
Each user has a secure account, ensuring personalized access and data isolation.
- Cross-Platform Access  
Users can access their Smart_Store data from web, mobile, or desktop apps.
- Backup & Recovery  
Automatic backups protect against data loss and allow recovery of deleted or corrupted entries.

## Here is a practical example of global storage:

```cpp
// Include Smart_Store's item management system
#include "t_manager/ItemManager.h"

// Include Smart_Store's logging system
#include "err_log/Logger.hpp"

// Standard library headers
#include <iostream>
#include <vector>
#include <thread>
#include <string>

// Include JSON library for serialization
#include <nlohmann/json.hpp>  // For JSON serialization

// Define a User class to represent employees in the system
class User {
public:
    std::string name;
    int id;
    std::string email;
    std::string role;
    int age;

    // Constructor to initialize a User with specific attributes
    User(const std::string& name, int id, const std::string& email, const std::string& role, int age)
        : name(name), id(id), email(email), role(role), age(age) {}

    // Default constructor for deserialization and fallback
    User() : name(""), id(0), email(""), role(""), age(0) {}

    // Convert User object to JSON format for export or logging
    nlohmann::json toJson() const {
        return {
            {"name", name},
            {"id", id},
            {"email", email},
            {"role", role},
            {"age", age}
        };
    }

    // Create a User object from JSON data (used during import)
    static User fromJson(const nlohmann::json& j) {
        return User(
            j.at("name").get<std::string>(),
            j.at("id").get<int>(),
            j.at("email").get<std::string>(),
            j.at("role").get<std::string>(),
            j.at("age").get<int>()
        );
    }
};

// Function to add a User to the Smart_Store system with a unique tag
void addEmployee(ItemManager& manager, int id) {
    auto user = std::make_shared<User>(
        "User_" + std::to_string(id),                         // Name
        id,                                                   // ID
        "user" + std::to_string(id) + "@store.com",           // Email
        "Staff",                                              // Role
        20 + (id % 10)                                        // Age (varied for demo)
    );

    // Register the user in the system with a tag like "emp_0", "emp_1", etc.
    manager.addItem(user, "emp_" + std::to_string(id));
}




int main() {
    GlobalItemManager& globalManager = GlobalItemManager::getInstance();
    globalManager.resetItemManager();  // Ensure clean state

    // Get the ItemManager instance from the global manager
    ItemManager& gb_manager = globalManager.getItemManager();

    // Add some employees to the system
    addEmployee(gb_manager, 1);
    addEmployee(gb_manager, 2);

    // Display all employees
    gb_manager.displayByTag("emp_1");

    // Export the current state to a JSON file
    gb_manager.exportToFile_Json("data.json");
    return 0;
}
```
## Expected output:
![global output](https://github.com/gem870/Smart_Store/blob/main/assets/Globalout.PNG)

