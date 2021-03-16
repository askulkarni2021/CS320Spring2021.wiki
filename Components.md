# Kudo
Displays a kudo.
props: to, from, message, key
used in Home.js line 93
<br>
`{kudos && employees[5] ? kudos.map((kudo, index) => { `
<br>
`     return <Kudo to={employees[kudo.to].name} from={employees[kudo.from].name} message={kudo.kudo} key={index}/>` 
<br>
`}) : 'loading'  }`

# Emoji
Properly displays an emoji in react (w/ proper attributes)
props: symbol, label
used whenever an emoji is needed

# Navbar
Navbar component
props: logout(logout function passed down from App.js)