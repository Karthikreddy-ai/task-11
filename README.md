user_profiles = {}
def add_user(user_id, name):
    if user_id in user_profiles:
        print(f"User ID {user_id} already exists.")
    else:
        user_profiles[user_id] = name
        print(f"Added user: {user_id} -> {name}")
def get_user(user_id):
    if user_id in user_profiles:
        print(f"User found: {user_id} -> {user_profiles[user_id]}")
    else:
        print(f"User ID {user_id} not found.")
def update_user(user_id, new_name):
    if user_id in user_profiles:
        old_name = user_profiles[user_id]
        user_profiles[user_id] = new_name
        print(f"Updated user {user_id}: {old_name} -> {new_name}")
    else:
        print(f"User ID {user_id} not found. Cannot update.")
def remove_user(user_id):
    if user_id in user_profiles:
        removed_name = user_profiles.pop(user_id)
        print(f"Removed user: {user_id} -> {removed_name}")
    else:
        print(f"User ID {user_id} not found. Cannot remove.")
print("\n--- Testing Dictionary Operations ---")
add_user(101, "Alice")
add_user(102, "Bob")
add_user(103, "Charlie")
print("Current profiles:", user_profiles)
get_user(101)
get_user(104)  # Non-existent ID
update_user(102, "Bobby")
update_user(104, "David")  # Non-existent ID
print("Current profiles:", user_profiles)
remove_user(103)
remove_user(105)  # Non-existent ID
print("Final profiles:", user_profiles)
