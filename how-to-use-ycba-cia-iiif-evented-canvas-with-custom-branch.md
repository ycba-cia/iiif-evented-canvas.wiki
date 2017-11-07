1) make change to src
2) >npm run build (this runs build script in package.json, 'npm install' any missing commands, specifically had to fix babel loader path to 'node_modules in web pack.config.js, this creates dist)
3) commit to Github
 

in mirador root directory:

npm install -S "git+https://github.com/ycba-cia/iiif-evented-canvas.git#ycba_thumb_string"

(this installs the node_modules.  The mirador Gruntfile.js is then configured in vendors array to pull in the node_modules/iiif-layout-functions/dist/iiif-layout-functions.umd.min.js)