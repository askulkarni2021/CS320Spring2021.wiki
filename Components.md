# Add Kudo
Enables a user to create a kudo<br>
props: getKudos, optional: toggleShowAddKudos<br> 
Used in Home.js and Navbar.js<br>
```jsx
<AddKudo getKudos={props.getKudos}/>
```

# Change Avatar 
Enables user to change their avatar utilizing avatar presets<br>

# Emoji
Properly displays an emoji in react (w/ proper attributes)<br>
props: symbol, label<br>
used whenever an emoji is needed<br>

# Kudo
Displays a kudo<br>
props: to, from, message, key<br>
used in Home.js <br>
```jsx
{kudos && employees[5] ? kudos.map((kudo, index) => { return <Kudo to={employees[kudo.to].name} from={employees[kudo.from].name} message={kudo.kudo} key={index}/> }) : 'loading' }
```

# Navbar
Navbar component<br>
props: logout(logout function passed down from App.js)<br>

# Rockstar
Rockstar component<br>
props: none<br>
Displays rockstar of the month on the home page.<br>
Uses the get_rockstar, profile_incoming, and uid_map_name endpoints<be>

# Rockstar Kudos
