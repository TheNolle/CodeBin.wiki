# Implementing Registration

To implement registration, you'll need to modify the existing code to include the necessary routes and database interactions. Follow these steps:

## Step 1: Update the Models
Add the `unique: true` attribute to the email field in the **User** schema to ensure that each user has a unique email address:
```js
const userSchema = new mongoose.Schema({
    //...
    email: { type: String, required: true, unique: true },
    //...
})
```

## Step 2: Create the Registration Form
Create a new EJS template called `register.ejs` in the `views` folder with the following content:
```ejs
<!DOCTYPE html>
<html lang="en">

<head>
    <title><%= locals.config.app.name %> • Register</title>
    <%- include('_metas.ejs') %>

    <link rel="stylesheet" href="/styles.css">
</head>

<body>
    <h1>Register</h1>
    <form action="/register" method="post">
        <input type="text" name="username" placeholder="Username" required>
        <input type="email" name="email" placeholder="Email" required>
        <input type="password" name="password" placeholder="Password" required>
        <button type="submit">Register</button>
    </form>
</body>

</html>
```

## Step 3: Add the Registration Route
Add a new GET route to render the registration form:
```js
app.get('/register', (request, response) => {
    response.render('register')
})
```

## Step 4: Implement the Registration Logic
Add a new POST route to handle the form submission and create a new user:
```js
app.post('/register', async (request, response) => {
    const { username, email, password } = request.body
    
    try {
        // Hash the password using your preferred hashing library, e.g., bcrypt
        const hashedPassword = await hashPassword(password)

        const newUser = new User({ username, email, password: hashedPassword })
        await newUser.save()

        response.redirect('/login')
    } catch (error) {
        // Handle registration errors, e.g., duplicate email
        response.render('register', { error: 'Registration failed. Please try again.' })
    }
})
```

Don't forget to import the necessary hashing library and create the `hashPassword` function.


## Step 5: Test the Registration
Start the server and visit the registration page at [http://localhost:3000/register](http://localhost:3000/register). Try registering a new user and logging in with the new account.

That's it! You have now implemented registration in your application.