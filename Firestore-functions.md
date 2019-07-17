```getData = () => { // pull data from Firestore```
    ```let arr = []```
    ```const db = fire.firestore()```
    ```db.collection('bois').get()```
      ```.then(sshot => {```
        ```console.log("snapshot: ", sshot)```
        ```sshot.forEach(doc => {```
          ```console.log('doc: ', doc)```
          ```console.log('doc.data(): ', doc.data())```
          ```arr.push(doc.data())```
        ```})```
        ```this.setState({ bois: arr })```
      ```})```
  ```}```