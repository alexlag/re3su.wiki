Задать спользуемые пути
```javascript
const PATHS = {
  root: path.resolve(__dirname, '.'),
  nodeModules: path.resolve(__dirname, './node_modules'),
  src: path.resolve(__dirname, './src'),
  dist: path.resolve(__dirname, './dist')
}
```

Настройки дев-сервера
```javascript
const DEV_SERVER = {
  hot: true,
  hotOnly: true,
  historyApiFallback: true,
  overlay: true,
  quiet: true
  // stats: 'verbose',
  // proxy: {
  //   '/api': 'http://localhost:3000'
  // },
}
```

Экспорт функции позволяет принимать параметры запуска, см [доки](https://webpack.js.org/configuration/configuration-types/#exporting-a-function)
```javascript
module.exports = (env = {}) => {
```

Вспомогательные переменные в зависимости от окружения
```javascript
  const isBuild = !!env.build
  const isDev = !env.build
  const isSourceMap = !!env.sourceMap || isDev
  const port = env.port || 8080
```

Непосредственно объект конфигурации
```javascript
  return {
```

Тип сорс мапов
```javascript
    devtool: isDev ? 'eval-source-map' : 'source-map',
````

Передаем настройки дев-серврера
```javascript
    devServer: Object.assign({}, DEV_SERVER, { port }),]
```

Относительно чего webpack будет считать относительные пути для лоадеров и энтри
```javascript
    context: PATHS.root,
```

Единственная точка входа в мой бандл, поддержка горячей замены реакта, полифил и непосредственно код
```javascript
    entry: {
      app: [
        'react-hot-loader/patch',
        'babel-polyfill',
        './src/index.js'
      ]
    },
```

Настройки результирующего бандла 
```javascript
    output: {
      path: PATHS.dist, // путь
      filename: isDev ? '[name].js' : '[name].[chunkhash:8].js', // хэш файлов при прод-сборке
      publicPath: '/' // начало путей при построении ссылок
      // chunkFilename: '[id].chunk.js',
    },
```

Дополнительные настройки того, как webpack решает, что грузить по путям
```javascript
    resolve: {
      alias: {
        Config$: isBuild ? 'config/dist' : 'config/dev' //  подмена алиаса 'Config$' в зависимости от окружения
      },
      extensions: ['.js', '.jsx', '.json'], // пытаться дописывать эти расширения
      modules: ['src', 'node_modules'] // в каких директориях искать модули 
    },
```

Настройки лоадеров, независимых от окружения
```javascript
    module: {
      rules: [
        {
          test: /\.jsx?$/,
          include: PATHS.src,
          use: 'babel-loader'
        },
        {
          test: /\.(ico|jpg|png|gif|eot|otf|webp|ttf|woff|woff2)(\?.*)?$/,
          use: 'file-loader?limit=100000'
        }, {
          test: /\.svg$/,
          use: 'file-loader'
        },

```

В дев окружении грузим стили инлайном, потому что это поддерживает горячую замену
```javascript
        // Dev loaders
        ...(isDev ? [
          {
            test: /\.css$/,
            use: ['style-loader', 'css-loader', 'postcss-loader'] // цепочка лоадеров применяется справа налево
          }, {
            test: /\.scss$/,
            use: ['style-loader', 'css-loader', 'postcss-loader', 'sass-loader']
          }
        ] : []),
```

А в прод вытаскиваем их в отдельные файлы, работает в связке с плагином
```javascript
        // Build loaders
        ...(isBuild ? [
          {
            test: /\.css$/,
            use: ExtractTextPlugin.extract({
              fallback: 'style-loader',
              use: ['css-loader', 'postcss-loader']
            })
          }, {
            test: /\.scss$/,
            use: ExtractTextPlugin.extract({
              fallback: 'style-loader',
              use: ['css-loader', 'postcss-loader', 'sass-loader']
            })
          }
        ] : [])
      ]
    },
```

Общие плагины
```javascript
    plugins: [
      new webpack.optimize.CommonsChunkPlugin({
        name: 'vendor',
        minChunks: (module) => module.context && module.context.indexOf('node_modules') !== -1
      }), // все, что в пути имеет node_modules выделяем в чанк с именем vendor
      new webpack.optimize.CommonsChunkPlugin({
        name: 'manifest'
      }), // все общее между главным чанком и vendor выделяем в еще один чанк(это вспомогательный код вебпака)
      new HtmlWebpackPlugin({
        template: './index.html',
        favicon: './favicon.ico'
      }), // Генерируем index.html с проставленными путями до файлов бандла
```

Дополнительные плагины для разработки
```javascript
      // Dev plugins
      ...(isDev ? [
        new webpack.DefinePlugin({
          'process.env': {
            NODE_ENV: JSON.stringify('development')
          },
          __DEVELOPMENT__: true
        }),  // задаем переменные окружения
        new FriendlyErrorsWebpackPlugin({
          compilationSuccessInfo: {
            messages: [`Your application is running here: http://localhost:${port}`]
          }
        }), // немного няшности
        new webpack.HotModuleReplacementPlugin({
          // multiStep: true, // better performance with many files
        }), // горячая замена модулей
        new webpack.NamedModulesPlugin() // использовать относительные пути для модулей вместо id
      ] : []),
```
Дополнительные плагины для сборки
```javascript
      // Build plugins
      ...(isBuild ? [
        new CleanWebpackPlugin(['dist']), // чистим старые файлы
        new webpack.DefinePlugin({
          'process.env': {
            NODE_ENV: JSON.stringify('production')
          },
          __DEVELOPMENT__: false
        }), // задаем переменные окружения
        new ExtractTextPlugin('[name].[contenthash:8].css'), // генерируем css файлы с соответствующим именем
        new webpack.LoaderOptionsPlugin({
          minimize: true,
          debug: false
        }), // немного легаси https://webpack.js.org/plugins/loader-options-plugin/
        new webpack.optimize.UglifyJsPlugin({
          uglifyOptions: {
            ie8: false,
            mangle: false
          },
          sourceMap: isSourceMap
        }) // минифицируем js код
      ] : [])
    ]
  }
}
```