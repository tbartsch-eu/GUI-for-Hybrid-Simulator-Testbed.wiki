* Webpack require inconv-lite hinders Electron building the app <br/>
"open your-project-folder/node_modules/iconv-lite/lib/index.js in a text editor. Then change therequire('something')() statements on line 145 and 148 to require('iconv-lite')" <br/>
https://github.com/ashtuchkin/iconv-lite/issues/204