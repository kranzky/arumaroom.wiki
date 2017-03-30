# API 

## List of videos

```GET /video```
```javascript
[  
   {  
      created_at:"2017-03-29 13:26:34",
      url:"https://leap.dev/videos/462e3f6e8cf081084b2077028cd3ce4e.mkv",
      image:"https://leap.dev/screenshots/50.jpg"
   },
   {  
      created_at:"2017-03-29 13:26:16",
      url:"https://leap.dev/videos/5dcf27ccc74e3bd95cb1cea94a9a0cfa.mkv",
      image:"https://leap.dev/screenshots/49.jpg"
   }
  ]
```



## Store Video from WebCam Stream

```POST /video/store```

## List of Phones (Victims) 

```GET /phone```

```javascript
[  
   {  
      id:27,
      mac:"mac",
      ip:"ip",
      name:"name",
      type:null,
      created_at:"2017-03-24 13:21:52",
      updated_at:"2017-03-24 13:21:52"
   }
]
```

# Socket Events

 ```video:created```

 ```phone:created```
