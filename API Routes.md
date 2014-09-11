**Server Models**
* **User** - Represents all types of users
* **Drink** - Represents all types of drinks
* **DrinkReview** - Review of a drink given by a user
* **Article** - General document. Markdown based.

**All models will have the following verbs:**
* _POST_ `/route` - Create model
* _GET_ `/route` - Read all models
* _GET_ `/route/:id` - Read model
* _PUT_ `/route/:id` - Update model
* _DELETE_ `/route/:id` - Delete model
