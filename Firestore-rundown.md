Firestore is based on the unit of a document.
A Document may look like this (Entries):  
> **alovelace**
> > first : "Ada"\
> > last : "Lovelace"\
> > born : 1815
  
You can have nested maps:
> name:
> > first: 'Ada'\
> > last: 'Lovelace'
  
And documents are stored in Collections (Tables):
> **Users**
> > **alovelace**
> > > first : "Ada"\
> > > last : "Lovelace"\
> > > born : 1815