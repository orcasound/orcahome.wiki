# Developer resources

## *nix

## OSX

Here are some tips for developers working on orcahome on OSX.

### Upgrade node before attempting install

If upon `npm run dev` you get something like:

```
dyld: Library not loaded: /usr/local/opt/icu4c/lib/libicui18n.67.dylib
  Referenced from: /usr/local/bin/node
  Reason: image not found
zsh: abort      npm run dev
```

Try upgrading node before installing, e.g. with `brew upgrade node`

## Windows
