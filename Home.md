Welcome to the cultusoft-server wiki!

```
npm install
npm install gulp-cli -g

```
To develop (watches changes in source and restarts express)

```
gulp dev
```

To run all tests
```
gulp test
```
To run a single test
```
gulp test --spec path/file
```

for example

```
gulp test --spec helpers/first
```
would run the test file in folder `src/helpers/first.spec.js`

To run all tests with code coverage validation
```
gulp code-coverage
```
To produce the production ready javascript files,

```
gulp
```
Which would run lint, typescript against the source files and runs tests. Final source files are in `dist` folder

