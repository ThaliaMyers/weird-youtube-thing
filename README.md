Idk. Someone on the internet asked for this.

## To install:
- Download the source code
- Go to chrome://extensions
- Enable developer mode
- Select 'Load Unpacked'
- Naviate to and then select the folder you downloaded.

### You can also just use basic CSS injection with some other extension or whatever
```css
.ytThumbnailViewModelImage::before {
  content: ''!important;
  position: absolute!important;
  inset: 0!important;
  background-image: url('https://github.com/ThaliaMyers/weird-youtube-thing/blob/main/the-image.png?raw=true')!important;
  background-size: 100px 100px!important;
  background-repeat: no-repeat!important;
  background-position: bottom left!important;
  pointer-events: none!important;
  z-index: 1!important;
}
```
