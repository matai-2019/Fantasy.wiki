```
getData = () => { // pull data from Firestore
    let arr = []
    const db = fire.firestore()
    db.collection('users').get()
      .then(sshot => {
        sshot.forEach(doc => {
          arr.push(doc.data())
        })
        this.setState({ users: arr })
      })
  }
```

**db.collections('users').get() **
This line returns a snapshot which contains a lot of info, but we will only need the docs. We can secure the docs by using a .forEach on the snapshot (passed into a .then)

**doc**
doc represents a document snapshot, again a lot of information, but we can pull out an object of all the entries of the document by using doc.data(), which returns
```
{id:1, ign: 'Anarun' } 