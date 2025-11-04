# MongoDB Shell (mongosh) Commands

## 🔍 Connect to MongoDB

**Connect to MongoDB container:**

```bash
docker exec -it dummybackend-mongodb mongosh -u admin -p admin123 --authenticationDatabase admin
```

## 📊 Basic Database Commands

**Show all databases:**

```javascript
show dbs
```

**Switch to your database:**

```javascript
use dummybackend
```

**Show all collections (tables):**

```javascript
show collections
```

**Show current database:**

```javascript
db.getName();
```

**Drop current database:**

```javascript
db.dropDatabase();
```

## 👥 User Collection Commands

**View all users:**

```javascript
db.users.find();
```

**View users in a pretty format:**

```javascript
db.users.find().pretty();
```

**Count total users:**

```javascript
db.users.countDocuments();
```

**Find a specific user by email:**

```javascript
db.users.findOne({ email: "john@example.com" });
```

**Find user by ID:**

```javascript
db.users.findOne({ _id: ObjectId("your_id_here") });
```

**View only specific fields (exclude password):**

```javascript
db.users.find({}, { password: 0 });
```

**View only username and email:**

```javascript
db.users.find({}, { username: 1, email: 1 });
```

**Find users by username:**

```javascript
db.users.find({ username: "john_doe" });
```

**Search users by partial email (regex):**

```javascript
db.users.find({ email: /example.com/ });
```

## 📈 Sorting and Limiting

**View latest 5 users:**

```javascript
db.users.find().sort({ createdAt: -1 }).limit(5);
```

**View oldest users:**

```javascript
db.users.find().sort({ createdAt: 1 }).limit(5);
```

**Sort by username alphabetically:**

```javascript
db.users.find().sort({ username: 1 });
```

## ✏️ Update Commands

**Update user email:**

```javascript
db.users.updateOne(
  { email: "old@example.com" },
  { $set: { email: "new@example.com" } }
);
```

**Update username:**

```javascript
db.users.updateOne(
  { _id: ObjectId("your_id_here") },
  { $set: { username: "new_username" } }
);
```

**Update multiple fields:**

```javascript
db.users.updateOne(
  { email: "user@example.com" },
  { $set: { username: "updated_name", updatedAt: new Date() } }
);
```

## 🗑️ Delete Commands

**Delete a user by email:**

```javascript
db.users.deleteOne({ email: "test@example.com" });
```

**Delete a user by ID:**

```javascript
db.users.deleteOne({ _id: ObjectId("your_id_here") });
```

**Delete multiple users:**

```javascript
db.users.deleteMany({ username: /test/ });
```

**Delete all users (⚠️ be careful!):**

```javascript
db.users.deleteMany({});
```

## 🔎 Advanced Queries

**Find users created after a specific date:**

```javascript
db.users.find({ createdAt: { $gt: new Date("2025-01-01") } });
```

**Find users with specific username pattern:**

```javascript
db.users.find({ username: { $regex: "^john", $options: "i" } });
```

**Count users by condition:**

```javascript
db.users.countDocuments({ email: /gmail.com/ });
```

**Check if email exists:**

```javascript
db.users.exists({ email: "test@example.com" });
```

## 📊 Aggregation Examples

**Group users by creation date:**

```javascript
db.users.aggregate([
  {
    $group: {
      _id: { $dateToString: { format: "%Y-%m-%d", date: "$createdAt" } },
      count: { $sum: 1 },
    },
  },
]);
```

**Get user statistics:**

```javascript
db.users.aggregate([
  {
    $group: {
      _id: null,
      totalUsers: { $sum: 1 },
      firstUser: { $min: "$createdAt" },
      lastUser: { $max: "$createdAt" },
    },
  },
]);
```

## 🔧 Index Management

**View all indexes:**

```javascript
db.users.getIndexes();
```

**Create an index:**

```javascript
db.users.createIndex({ email: 1 });
```

**Drop an index:**

```javascript
db.users.dropIndex("email_1");
```

## 💡 Utility Commands

**Get collection statistics:**

```javascript
db.users.stats();
```

**View collection schema:**

```javascript
db.users.findOne();
```

**Clear screen:**

```javascript
cls;
```

**Exit mongosh:**

```javascript
exit;
```

## 🚀 Quick One-Liners (Without Entering mongosh)

**View all users:**

```bash
docker exec -it dummybackend-mongodb mongosh -u admin -p admin123 --authenticationDatabase admin dummybackend --eval "db.users.find().pretty()"
```

**Count users:**

```bash
docker exec -it dummybackend-mongodb mongosh -u admin -p admin123 --authenticationDatabase admin dummybackend --eval "db.users.countDocuments()"
```

**Delete all users:**

```bash
docker exec -it dummybackend-mongodb mongosh -u admin -p admin123 --authenticationDatabase admin dummybackend --eval "db.users.deleteMany({})"
```

## 📝 Tips

- Use `.pretty()` for readable JSON output
- Use `.limit(n)` to limit results
- Use `.sort()` to order results
- Always backup data before bulk deletions
- Use `{ password: 0 }` projection to exclude sensitive fields
