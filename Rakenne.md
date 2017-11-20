### Kansiorakenne
```
NodeTest
│   .babelrc
│   .gitignore
│   config_tmpl.txt
│   index.html
│   main.js
│   package-lock.json
│   package.json
│   webpack.config.js
│
├───app
│   │   index.js
│   │
│   ├───components
│   │       add-modal.js
│   │       delete-modal.js
│   │       list-item.js
│   │       modify-list-item.js
│   │       navbar.js
│   │
│   └───views
│       │   login-view.js
│       │   main-view.js
│       │   register-view.js
│       │
│       └───subviews
│               add.js
│               listing.js
│               profile.js
│
├───fonts
│       fontawesome-webfont.eot
│       fontawesome-webfont.svg
│       fontawesome-webfont.ttf
│       fontawesome-webfont.woff
│       fontawesome-webfont.woff2
│       FontAwesome.otf
│
├───functions
│       change-password.js
│       create-token.js
│       delete-monster.js
│       get-all-monsters.js
│       get-monster.js
│       get-user.js
│       insert-new-monster.js
│       insert-new-user.js
│       login.js
│       modify-monster.js
│       validate-password.js
│       validate-user.js
│       verify-username.js
│
└───public
        bundle.js
        font-awesome.min.css
        style.css
```

Huomioitavaa rakenteessa on se, että App-kansio pitää sisällään kaiken front-end koodin ja se bundlataan Webpackillä bundle.js-tiedostoon. Public ja Fonts-kansiot puolestaan laitetaan staattisiksi resursseiksi, eli niihin pääsee vapaasti käsiksi koodista ja selaimesta. Functions-kansio puolestaan pitää sisällään Node-serverin koodin suurimmilta osin, lukuunottamatta main.js:ää, joka on Entry-Point koko sovellukselle.

|[<- Edellinen](https://github.com/Jamppa88/NodeTest/wiki/Johdanto)|[Seuraava ->](https://github.com/Jamppa88/NodeTest/wiki/UML-kaavio)|
|:-:|:-:|