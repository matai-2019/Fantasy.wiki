`  getData = () => { // pull data from Firestore
    let arr = []
    const db = fire.firestore()
    db.collection('users').get()
      .then(sshot => {
        sshot.forEach(doc => {
          arr.push(doc.data())
        })
        this.setState({ users: arr })
      })
  }`