# Getting Started

# Quick start

- Register with a solid pod if you have not already
- Login to your solid pod
- Click on *create bookmark*
- Add a bookmark to your pod

# On type indexes (Now obsolete)

## The markup below is now generated automatically, and left here as a guide only

Getting started with bookmarks, in two steps

We are assuming you have registered with a solid pod.  This short guild will show you how to create a book mark file and link it to your solid identity.

To edit a file use the source button described [here](https://github.com/solid/userguide#source)

## Navigate to your settings directory

    open in your solid pod the file : 

    <URL_OF_YOUR_SOLID_POD>/settings/publicTypeIndex.ttl

## Create a type index

add the following entry

```
<#Bookmark> a <http://www.w3.org/ns/solid/terms#TypeRegistration> ;
    <http://www.w3.org/ns/solid/terms#forClass> <http://www.w3.org/2002/01/bookmark#Bookmark> ;
    <http://www.w3.org/ns/solid/terms#instance> </public/bookmarks.ttl> .
```

Now your bookmarks will be stored in `/public/bookmarks.ttl`