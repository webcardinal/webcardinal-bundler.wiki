1. Clone **webcardinal-bundler** repository
```
git clone https://github.com/webcardinal/webcardinal-bundler
```

2. Install the bundler
```
cd webcardinal-bundler && npm install
```

3. Bring the latest **webcardinal-components** in the future release
```
npm run release
```
4. Freeze it
```
npm run freeze
```
5. Check the `octopus-freeze.json`
```
git diff octopus-freeze.json
```
