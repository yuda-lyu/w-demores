# w-demores
Resources for demo.

![language](https://img.shields.io/badge/language-JavaScript-orange.svg) 
[![npm version](http://img.shields.io/npm/v/w-demores.svg?style=flat)](https://npmjs.org/package/w-demores) 
[![license](https://img.shields.io/npm/l/w-demores.svg?style=flat)](https://npmjs.org/package/w-demores) 
[![npm download](https://img.shields.io/npm/dt/w-demores.svg)](https://npmjs.org/package/w-demores) 
[![npm download](https://img.shields.io/npm/dm/w-demores.svg)](https://npmjs.org/package/w-demores) 
[![jsdelivr download](https://img.shields.io/jsdelivr/npm/hm/w-demores.svg)](https://www.jsdelivr.com/package/npm/w-demores)

## 定位
示範用之音訊、資料、圖片、3D模型與影片素材包

## 何時用 / 不適用
- 適用:開發範例或展示頁時,需要現成之音訊、JSON資料、圖片、STL模型或影片(mp4、m3u8)素材
- 適用:以相對路徑`node_modules/w-demores/res/`取用固定之示範檔
- 不適用:本套件不提供任何函數
- 不適用:要抓取實際之財經或新聞資料,請用`w-dwdata-hub`等`w-dwdata`家族套件

## API 一覽
<!-- wpt:api:start -->
(發布時由 modifyReadme 依 JSDoc 產生)
<!-- wpt:api:end -->

## Installation

### Using npm:
```alias
npm i w-demores
```

## 用法

```alias
import fs from 'fs'
import dataCivilSoilCodeIcon from 'w-demores/res/data/dataCivilSoilCodeIcon.mjs'

//JSON檔
let aapl = JSON.parse(fs.readFileSync('./node_modules/w-demores/res/data/dataAAPL.json', 'utf8'))
console.log(Array.isArray(aapl), aapl.length)
// => true 501

//ES module
console.log(typeof dataCivilSoilCodeIcon)
// => object
```

## Documentation
Resource files are in the [res](https://github.com/yuda-lyu/w-demores/tree/master/res) folder: `audio`, `data`, `img`, `model`, `video`.
