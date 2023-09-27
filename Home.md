Welcome to the eaglys-web wiki!

## ts-migrate

1. Add TypeScript
1. create tsconfig.json
1. do rename
1. do migrate
1. resolve errors

参考:

- [How to Migrate a React App to TypeScript](https://www.sitepoint.com/how-to-migrate-a-react-app-to-typescript/)
- [ts-migrateでCreate React Appから作ったReactアプリを雑にTypeScript化する](https://wp-kyoto.net/migrate-create-react-app-from-javascript-to-typescript-by-using-ts-migrate/)

### Add TypeScript

```
npm install --save typescript @types/node @types/react @types/react-dom @types/jest
```

### create tsconfig.json

```
npx tsc --init
```

### do rename

```
npx ts-migrate rename ./
```

### do migrate

```
npx ts-migrate migrate ./
```

### resolve errors

💪 あとは自力でガンバレ ❗ 

## interface OR type
https://zenn.dev/luvmini511/articles/6c6f69481c2d17