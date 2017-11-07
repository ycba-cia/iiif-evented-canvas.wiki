implemented variation of above and it appears to work w/ getty iiif as string as resource.
http://www.getty.edu/art/collection/objects/530/herman-nauwincx-and-willem-schellinks-mountain-landscape-with-river-and-wagon-dutch-1650-to-1675/?dz=0.5533,0.5941,1.12

```
  var id = resource['@id'];
  if (typeof id === 'undefined') {
    id = resource;
  }
  if(!id.toLowerCase().match(/^.*\.(png|jpg|jpeg|gif)$/)) { // it is still a service URL
    var format = getResourceFormat(resource.format);
    if (resource.service) {
      return resource.service['@id'] + buildResourceSize() + '0/' + getTileBasename() + '.' + format;
    } else {
      return id;
    }
  }
  else { // we still don't want the full size
    return id.replace("/full/full/", buildResourceSize());
  }
};
```