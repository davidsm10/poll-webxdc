# poll-webxdc

Simple poll [webxdc](https://webxdc.org)

![Screenshot of a window with a "New Poll" web form with fields "Question", 5 "Answer" fields with each having a "Trash" button, "Add Answer" button, and toggles "Allow multiple votes", "Allow changing votes"](https://github.com/user-attachments/assets/afc6adb1-1f4b-42a9-bbb7-a2d0be71f0ba)

## Development

### Install dependencies

```
pnpm install
```

### Test in the browser

```
pnpm run dev
```

And after the server starts run the webxdc-dev tool for better testing:

```
pnpm run webxdc-dev
```

### Build

```
pnpm run build
```

You can set `NODE_ENV=debug` to include [eruda](https://github.com/liriliri/eruda).

```
NODE_ENV=debug pnpm run build
```
