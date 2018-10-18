# Getting Started

Getting started with bookmarks, in two steps

We are assuming you have registered with a solid pod.  This short guild will show you how to create a book mark file and link it to your solid identity.

## Navigate to your settings directory

    open in your solid pod the file : 

    /settings/publicTypeIndex.ttl

## Create a type index

add the following entry

```
<#Bookmark> a solid:TypeRegistration ;
    solid:forClass <http://www.w3.org/2002/01/bookmark#Bookmark> ;
    solid:instance </public/bookmarks.ttl> .
```

Now your bookmarks will be stored in `/public/bookmarks.ttl`