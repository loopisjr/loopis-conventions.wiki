Estrutura de pastas de projetos em React Native devem ser organizadas seguindo esse modelo
 
 ```
 Project
├── src
│   ├── App.js
│   ├── routes.js
│   ├── pages
│   │   └── Users
│   │   │   └── Auth
│   │   │   │   └── index.js
│   │   │   │   └── styles.js
│   │   │   │   └── components (optional) 
│   │   │   └── Update
│   │   │   │   └── index.js
│   │   │   │   └── styles.js
│   │   │   │   └── components (optional) 
│   │   │   └── ...
│   │   └── ...
│   ├── services
│   │   └── api.js
│   │   └── ... 
│   ├── global.css (optional)  
│   ├── assets (optional)
│   │   └── ...
│   ├── config (optional)
│   │   └── ...
│   ├── components (optional)
│   │   └── ...
│   ├── utils (optional)
│   │   └── …
├── index.js
└── .gitignore

 ```
