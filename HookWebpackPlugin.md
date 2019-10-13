*This content was generated from the documentation written [here](https://github.com/AlexisPuga/hook-webpack-plugin/blob/master/src/HookWebpackPlugin.js).*

## Classes

<dl>
<dt><a href="#HookWebpackPlugin">HookWebpackPlugin</a></dt>
<dd><p>A hook injector for Webpack config.</p>
</dd>
</dl>

## Members

<dl>
<dt><a href="#hookName">hookName</a> : <code>string</code></dt>
<dd></dd>
<dt><a href="#hookFn">hookFn</a> : <code><a href="#hookFn">hookFn</a></code></dt>
<dd></dd>
<dt><a href="#options">options</a> : <code><a href="#options">options</a></code></dt>
<dd></dd>
</dl>

## Typedefs

<dl>
<dt><a href="#options">options</a> : <code>object</code></dt>
<dd><p>Options for <a href="#HookWebpackPlugin">HookWebpackPlugin</a>.</p>
</dd>
<dt><a href="#hookFn">hookFn</a> : <code>function</code></dt>
<dd><p>The listener for the hook.</p>
</dd>
<dt><a href="#hookName">hookName</a> : <code>string</code></dt>
<dd><p>A valid compiler/compilation hook, like &quot;done&quot;... See:</p>
<ul>
    <li><a href='https://webpack.js.org/api/compiler-hooks/' target='_blank'>Compiler hooks</a>.</li>
    <li><a href='https://webpack.js.org/api/compilation-hooks/' target='_blank'>Compilation hooks</a>.</li>
</ul>
<em>Keep in mind that compilation hooks are expected to be inside a compiler hook.</em></dd>
<dt><a href="#webpackContext">webpackContext</a> : <code>Compiler</code> | <code>Compilation</code></dt>
<dd><p>The Compiler or Compilation instance from Webpack.</p>
</dd>
</dl>

<a name="HookWebpackPlugin"></a>

## HookWebpackPlugin
A hook injector for Webpack config.

**Kind**: global class  

* [HookWebpackPlugin](#HookWebpackPlugin)
    * [new HookWebpackPlugin(hookName, hookFn, [opts])](#new_HookWebpackPlugin_new)
    * [.apply(webpackContext)](#HookWebpackPlugin+apply) ↩︎

<a name="new_HookWebpackPlugin_new"></a>

### new HookWebpackPlugin(hookName, hookFn, [opts])

| Param | Type | Description |
| --- | --- | --- |
| hookName | [<code>hookName</code>](#hookName) | The name of a compiler/compilation hook. |
| hookFn | [<code>hookFn</code>](#hookFn) | The listener for the hook. |
| [opts] | [<code>options</code>](#options) | Some options. |

**Example** *(Using compiler hooks)*  
```js
// webpack.config.js
plugins: [
    new HookWebpackPlugin('shouldEmit', function compilerHook (compilation) {
        return false;
    }),
    new HookWebpackPlugin('emit', function compilerHook (compilation) {
        // Never got called.
    })
]
```
**Example** *(Using compilation hooks)*  
```js
// webpack.config.js
plugins: [
    new HookWebpackPlugin('emit', function compilerHook (compilation) {
        new HookWebpackPlugin('seal', function compilationHook (module) {
            // ...
        }).apply(compilation);
    })
]
```
**Example** *([Beta] Intercepting another plugin)*  
```js
// webpack.config.js
plugins: [
    new HookWebpackPlugin('shouldEmit', () => false, {'pluginName': 'ThirdPartyPlugin'}),
    new ThirdPartyPlugin(options) // Never emitted.
]
```
<a name="HookWebpackPlugin+apply"></a>

### hookWebpackPlugin.apply(webpackContext) ↩︎
Use `tap` or `tapAsync` to inject a hook during the compilation process.

**Kind**: instance method of [<code>HookWebpackPlugin</code>](#HookWebpackPlugin)  
**Chainable**  

| Param | Type |
| --- | --- |
| webpackContext | <code>Compiler</code> \| <code>Compilation</code> | 

<a name="hookName"></a>

## hookName : <code>string</code>
**Kind**: global variable  
<a name="hookFn"></a>

## hookFn : [<code>hookFn</code>](#hookFn)
**Kind**: global variable  
<a name="options"></a>

## options : [<code>options</code>](#options)
**Kind**: global variable  
<a name="options"></a>

## options : <code>object</code>
Options for [HookWebpackPlugin](#HookWebpackPlugin).

**Kind**: global typedef  
**Properties**

| Name | Type | Default |
| --- | --- | --- |
| [sync] | <code>boolean</code> | <code>false</code> | 
| [pluginName] | <code>string</code> | <code>&quot;HookWebpackPlugin&quot;</code> | 

<a name="hookFn"></a>

## hookFn : <code>function</code>
The listener for the hook.

**Kind**: global typedef  
**this**: [<code>HookWebpackPlugin</code>](#HookWebpackPlugin)  

| Param | Type | Description |
| --- | --- | --- |
| ...args | <code>\*</code> | The hook arguments. |

<a name="hookName"></a>

## hookName : <code>string</code>
A valid compiler/compilation hook, like "done"... See:
<ul>
    <li><a href='https://webpack.js.org/api/compiler-hooks/' target='_blank'>Compiler hooks</a>.</li>
    <li><a href='https://webpack.js.org/api/compilation-hooks/' target='_blank'>Compilation hooks</a>.</li>
</ul>
<em>Keep in mind that compilation hooks are expected to be inside a compiler hook.</em>

**Kind**: global typedef  
<a name="webpackContext"></a>

## webpackContext : <code>Compiler</code> \| <code>Compilation</code>
The Compiler or Compilation instance from Webpack.

**Kind**: global typedef  
