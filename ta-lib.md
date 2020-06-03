<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [talib](#talib)
- [node-talib](#node-talib)
  - [Installation](#installation)
  - [Building](#building)
  - [Examples](#examples)
  - [TypeScript Examples](#typescript-examples)
  - [Recent Changes](#recent-changes)
  - [License](#license)
- [Enums](#enums)
  - [Enumeration: MAType](#enumeration-matype)
    - [Index](#index)
    - [Enumeration members](#enumeration-members)
- [talib](#talib-1)
  - [Index](#index-1)
    - [Modules](#modules)
- [Interfaces](#interfaces)
  - [Interface: IExecute](#interface-iexecute)
    - [Hierarchy](#hierarchy)
    - [Indexable](#indexable)
    - [Index](#index-2)
    - [Properties](#properties)
  - [Interface: IExecutionResult ‹**TResult**›](#interface-iexecutionresult-%E2%80%B9tresult%E2%80%BA)
    - [Type parameters](#type-parameters)
    - [Hierarchy](#hierarchy-1)
    - [Index](#index-3)
    - [Properties](#properties-1)
  - [Interface: IExplainResult](#interface-iexplainresult)
    - [Hierarchy](#hierarchy-2)
    - [Index](#index-4)
    - [Properties](#properties-2)
  - [Interface: IExplanationField](#interface-iexplanationfield)
    - [Hierarchy](#hierarchy-3)
    - [Index](#index-5)
    - [Properties](#properties-3)
  - [Interface: IExplanationOption](#interface-iexplanationoption)
    - [Hierarchy](#hierarchy-4)
    - [Index](#index-6)
    - [Properties](#properties-4)
- [Modules](#modules-1)
  - [Module: "index"](#module-index)
    - [Index](#index-7)
    - [Cycle Indicators Functions](#cycle-indicators-functions)
    - [Math Operators Functions](#math-operators-functions)
    - [Math Transform Functions](#math-transform-functions)
    - [Momentum Indicators Functions](#momentum-indicators-functions)
    - [Other Functions](#other-functions)
    - [Overlap Studies Functions](#overlap-studies-functions)
    - [Pattern Recognition Functions](#pattern-recognition-functions)
    - [Price Transform Functions](#price-transform-functions)
    - [Statistic Functions Functions](#statistic-functions-functions)
    - [Volatility Indicators Functions](#volatility-indicators-functions)
    - [Volume Indicators Functions](#volume-indicators-functions)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->


<a name="readmemd"></a>

[talib](#readmemd) › [Globals](#globalsmd)

# talib

# node-talib

A thin [node.js](http://nodejs.org) wrapper around [TA-LIB](http://ta-lib.org/), a technical analysis library with 100+ [indicators](http://ta-lib.org/function.html) such as ADX, MACD, RSI, Stochastic, Bollinger Bands, TRIX and candlestick pattern recognition.

## Installation

To install the most recent release from npm, run:

    npm install drorgl/node-talib

## Building

The source code is available at [github](http://github.com/drorgl/node-talib). You can either clone the repository or download a zip file of the latest release.

Once you have the source, you can build the module by running

	npm install

in the main directory. If everything goes well, the module will be available in the build/Release folder.

## Examples

TALib is very simple to use.

``` js
// load the module and display its version
var talib = require('./build/Release/talib');
console.log("TALib Version: " + talib.version);

// Display all available indicator function names
var functions = talib.functions;
for (i in functions) {
	console.log(functions[i].name);
}
```

Assuming the market data is readily available, you can calculate an indicator by calling the `execute` function with the name of the indicator and required input parameters.

``` js
// market data as arrays
var marketData = { open: [...], close: [...], high: [...], low: [...], volume: [...] };

// execute Average Directional Movement Index indicator with time period 9
talib.execute({
    name: "ADX",
    startIdx: 0,
    endIdx: marketData.close.length - 1,
    high: marketData.high,
    low: marketData.low,
    close: marketData.close,
    optInTimePeriod: 9
}, function (err, result) {

    console.log("ADX Function Results:");
    console.log(result);

});
```

Input parameters can be discovered by:

``` js
// Retreive Average Directional Movement Index indicator specifications
var function_desc = talib.explain("ADX");
console.dir(function_desc);

{
  // Function Name
  name: 'ADX',

  // Function Group Name
  group: 'Momentum Indicators',

  // Function Description
  hint: 'Average Directional Movement Index',

  // Input Parameters
  inputs:
   [ {
       // Parameter Name
       name: 'inPriceHLC',

       // Parameter Type
       //   price, real, or integer
       type: 'price',

       // Parameter keys to be passed in when calling the function
       //   open, high, low, close, volume,
       //   openinterest, or timestamp
       flags: [ 'high', 'low', 'close' ] } ],

  // Optional Input Parameters
  optInputs:
   [ {
       // Parameter Name
       name: 'optInTimePeriod',

       // Parameter Display Label
       displayName: 'Time Period',

       // Parameter Default Value
       defaultValue: 14,

       // Parameter Description
       hint: 'Number of period',

       // Parameter Type
       //   real_range, real_integer,
       //   integer_range, or integer_list
       type: 'range_integer' } ],

  // Output Values
  outputs:
   [ {
       // Value Name
       name: 'outReal',

       // Value Type
       //   real or integer
       type: 'real',

       // Suggested Value Visualization Hint
       //   line, line_dot, line_dash, dot,
       //   histogram, pattern_bool, pattern_bull_bear,
       //   pattern_strength, positive, negative, zero,
       //   limit_upper, or limit_lower
       flags: [ 'line' ] } ] }
```

Some indicators require or accept a `optInMAType` flag:

```
SMA   = 0
EMA   = 1
WMA   = 2
DEMA  = 3
TEMA  = 4
TRIMA = 5
KAMA  = 6
MAMA  = 7
T3    = 8
```

For working examples look in the `examples/` directory. You can execute the examples using node.

	node examples/adx.js

## TypeScript Examples
All examples have been converted to typescript in drorgl/node-talib repository, documentation coming soon or you can look at index.ts for further information

## Recent Changes

```
1.0.0 2017-10-28 (Dror Gluska):
	Major overhaul
	Update ta-lib to latest (0.4)
	create a generic build in binding.gyp, should work with most if not all OSs
	Add build for ta-lib tests (under build/Debug/ta_regtest or build/Release/ta_regtest)
	Add TypeScript typings
	Add funtion definitions
	Add async functions
```

## License

Copyright (c) 2012-2017 Mustafa Oransel

This library is free software; you can redistribute it and/or
modify it under the terms of the GNU Lesser General Public
License as published by the Free Software Foundation; either
version 3 of the License, or (at your option) any later version.

This library is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU
Lesser General Public License for more details.

# Enums


<a name="enums_index_matypemd"></a>

[talib](#readmemd) › [Globals](#globalsmd) › ["index"](#modules_index_md) › [MAType](#enums_index_matypemd)

## Enumeration: MAType

Moving Average Type

### Index

#### Enumeration members

* [Dema](#dema)
* [Ema](#ema)
* [Kama](#kama)
* [Mama](#mama)
* [Sma](#sma)
* [T3](#t3)
* [Tema](#tema)
* [Trima](#trima)
* [Wma](#wma)

### Enumeration members

####  Dema

• **Dema**: = 3

*Defined in [index.ts:109](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L109)*

Double Exponential

___

####  Ema

• **Ema**: = 1

*Defined in [index.ts:105](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L105)*

Exponential

___

####  Kama

• **Kama**: = 6

*Defined in [index.ts:115](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L115)*

Kaufman Adaptive

___

####  Mama

• **Mama**: = 7

*Defined in [index.ts:117](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L117)*

Mesa Adaptive

___

####  Sma

• **Sma**: = 0

*Defined in [index.ts:103](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L103)*

Simple

___

####  T3

• **T3**: = 8

*Defined in [index.ts:119](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L119)*

Triple Exponential T3

___

####  Tema

• **Tema**: = 4

*Defined in [index.ts:111](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L111)*

Triple Exponential

___

####  Trima

• **Trima**: = 5

*Defined in [index.ts:113](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L113)*

Triangular

___

####  Wma

• **Wma**: = 2

*Defined in [index.ts:107](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L107)*

Weighted


<a name="globalsmd"></a>

[talib](#readmemd) › [Globals](#globalsmd)

# talib

## Index

### Modules

* ["index"](#modules_index_md)

# Interfaces


<a name="interfaces_index_iexecutemd"></a>

[talib](#readmemd) › [Globals](#globalsmd) › ["index"](#modules_index_md) › [IExecute](#interfaces_index_iexecutemd)

## Interface: IExecute

### Hierarchy

* **IExecute**

### Indexable

* \[ **params**: *string*\]: number[] | number | string

### Index

#### Properties

* [endIdx](#endidx)
* [name](#name)
* [startIdx](#startidx)

### Properties

####  endIdx

• **endIdx**: *number*

*Defined in [index.ts:67](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L67)*

___

####  name

• **name**: *string*

*Defined in [index.ts:65](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L65)*

___

####  startIdx

• **startIdx**: *number*

*Defined in [index.ts:66](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L66)*


<a name="interfaces_index_iexecutionresultmd"></a>

[talib](#readmemd) › [Globals](#globalsmd) › ["index"](#modules_index_md) › [IExecutionResult](#interfaces_index_iexecutionresultmd)

## Interface: IExecutionResult ‹**TResult**›

### Type parameters

▪ **TResult**

### Hierarchy

* **IExecutionResult**

### Index

#### Properties

* [begIndex](#begindex)
* [nbElement](#nbelement)
* [result](#result)

### Properties

####  begIndex

• **begIndex**: *number*

*Defined in [index.ts:72](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L72)*

___

####  nbElement

• **nbElement**: *number*

*Defined in [index.ts:73](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L73)*

___

####  result

• **result**: *TResult*

*Defined in [index.ts:74](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L74)*


<a name="interfaces_index_iexplainresultmd"></a>

[talib](#readmemd) › [Globals](#globalsmd) › ["index"](#modules_index_md) › [IExplainResult](#interfaces_index_iexplainresultmd)

## Interface: IExplainResult

function usage explanation

### Hierarchy

* **IExplainResult**

### Index

#### Properties

* [group](#group)
* [hint](#hint)
* [inputs](#inputs)
* [name](#name)
* [optInputs](#optinputs)
* [outputs](#outputs)

### Properties

####  group

• **group**: *string*

*Defined in [index.ts:38](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L38)*

function group, i.e. Math Operators Functions, Momentum Indicators Functions etc'

___

####  hint

• **hint**: *string*

*Defined in [index.ts:40](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L40)*

function description

___

####  inputs

• **inputs**: *[IExplanationField](#interfaces_index_iexplanationfieldmd)[]*

*Defined in [index.ts:42](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L42)*

inputs for the function

___

####  name

• **name**: *string*

*Defined in [index.ts:36](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L36)*

name of the function

___

####  optInputs

• **optInputs**: *[IExplanationOption](#interfaces_index_iexplanationoptionmd)[]*

*Defined in [index.ts:44](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L44)*

optional inputs for the function

___

####  outputs

• **outputs**: *[IExplanationField](#interfaces_index_iexplanationfieldmd)[]*

*Defined in [index.ts:46](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L46)*

outputs for the function execution


<a name="interfaces_index_iexplanationfieldmd"></a>

[talib](#readmemd) › [Globals](#globalsmd) › ["index"](#modules_index_md) › [IExplanationField](#interfaces_index_iexplanationfieldmd)

## Interface: IExplanationField

### Hierarchy

* **IExplanationField**

### Index

#### Properties

* [0](#0)
* [flags](#flags)
* [name](#name)
* [type](#type)

### Properties

####  0

• **0**: *string*

*Defined in [index.ts:19](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L19)*

___

####  flags

• **flags**: *any*

*Defined in [index.ts:20](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L20)*

___

####  name

• **name**: *string*

*Defined in [index.ts:17](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L17)*

___

####  type

• **type**: *string*

*Defined in [index.ts:18](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L18)*


<a name="interfaces_index_iexplanationoptionmd"></a>

[talib](#readmemd) › [Globals](#globalsmd) › ["index"](#modules_index_md) › [IExplanationOption](#interfaces_index_iexplanationoptionmd)

## Interface: IExplanationOption

### Hierarchy

* **IExplanationOption**

### Index

#### Properties

* [defaultValue](#defaultvalue)
* [displayName](#displayname)
* [hint](#hint)
* [name](#name)
* [type](#type)

### Properties

####  defaultValue

• **defaultValue**: *number*

*Defined in [index.ts:26](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L26)*

___

####  displayName

• **displayName**: *string*

*Defined in [index.ts:25](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L25)*

___

####  hint

• **hint**: *string*

*Defined in [index.ts:27](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L27)*

___

####  name

• **name**: *string*

*Defined in [index.ts:24](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L24)*

___

####  type

• **type**: *string*

*Defined in [index.ts:28](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L28)*

# Modules


<a name="modules_index_md"></a>

[talib](#readmemd) › [Globals](#globalsmd) › ["index"](#modules_index_md)

## Module: "index"

**`module`** default

### Index

#### Enumerations

* [MAType](#enums_index_matypemd)

#### Interfaces

* [IExecute](#interfaces_index_iexecutemd)
* [IExecutionResult](#interfaces_index_iexecutionresultmd)
* [IExplainResult](#interfaces_index_iexplainresultmd)
* [IExplanationField](#interfaces_index_iexplanationfieldmd)
* [IExplanationOption](#interfaces_index_iexplanationoptionmd)

#### Cycle Indicators Functions

* [HT_DCPERIOD](#ht_dcperiod)
* [HT_DCPHASE](#ht_dcphase)
* [HT_PHASOR](#ht_phasor)
* [HT_SINE](#ht_sine)
* [HT_TRENDMODE](#ht_trendmode)

#### Math Operators Functions

* [ADD](#add)
* [DIV](#div)
* [MAX](#max)
* [MAXINDEX](#maxindex)
* [MIN](#min)
* [MININDEX](#minindex)
* [MINMAX](#minmax)
* [MINMAXINDEX](#minmaxindex)
* [MULT](#mult)
* [SUB](#sub)
* [SUM](#sum)

#### Math Transform Functions

* [ACOS](#acos)
* [ASIN](#asin)
* [ATAN](#atan)
* [CEIL](#ceil)
* [COS](#cos)
* [COSH](#cosh)
* [EXP](#exp)
* [FLOOR](#floor)
* [LN](#ln)
* [LOG10](#log10)
* [SIN](#sin)
* [SINH](#sinh)
* [SQRT](#sqrt)
* [TAN](#tan)
* [TANH](#tanh)

#### Momentum Indicators Functions

* [ADX](#adx)
* [ADXR](#adxr)
* [APO](#apo)
* [AROON](#aroon)
* [AROONOSC](#aroonosc)
* [BOP](#bop)
* [CCI](#cci)
* [CMO](#cmo)
* [DX](#dx)
* [MACD](#macd)
* [MACDEXT](#macdext)
* [MACDFIX](#macdfix)
* [MFI](#mfi)
* [MINUS_DI](#minus_di)
* [MINUS_DM](#minus_dm)
* [MOM](#mom)
* [PLUS_DI](#plus_di)
* [PLUS_DM](#plus_dm)
* [PPO](#ppo)
* [ROC](#roc)
* [ROCP](#rocp)
* [ROCR](#rocr)
* [ROCR100](#rocr100)
* [RSI](#rsi)
* [STOCH](#stoch)
* [STOCHF](#stochf)
* [STOCHRSI](#stochrsi)
* [TRIX](#trix)
* [ULTOSC](#ultosc)
* [WILLR](#willr)

#### Other Functions

* [execute](#execute)
* [execute_async](#execute_async)
* [explain](#explain)
* [functions](#functions)
* [version](#version)

#### Overlap Studies Functions

* [BBANDS](#bbands)
* [DEMA](#dema)
* [EMA](#ema)
* [HT_TRENDLINE](#ht_trendline)
* [KAMA](#kama)
* [MA](#ma)
* [MAMA](#mama)
* [MAVP](#mavp)
* [MIDPOINT](#midpoint)
* [MIDPRICE](#midprice)
* [SAR](#sar)
* [SAREXT](#sarext)
* [SMA](#sma)
* [T3](#t3)
* [TEMA](#tema)
* [TRIMA](#trima)
* [WMA](#wma)

#### Pattern Recognition Functions

* [CDL2CROWS](#cdl2crows)
* [CDL3BLACKCROWS](#cdl3blackcrows)
* [CDL3INSIDE](#cdl3inside)
* [CDL3LINESTRIKE](#cdl3linestrike)
* [CDL3OUTSIDE](#cdl3outside)
* [CDL3STARSINSOUTH](#cdl3starsinsouth)
* [CDL3WHITESOLDIERS](#cdl3whitesoldiers)
* [CDLABANDONEDBABY](#cdlabandonedbaby)
* [CDLADVANCEBLOCK](#cdladvanceblock)
* [CDLBELTHOLD](#cdlbelthold)
* [CDLBREAKAWAY](#cdlbreakaway)
* [CDLCLOSINGMARUBOZU](#cdlclosingmarubozu)
* [CDLCONCEALBABYSWALL](#cdlconcealbabyswall)
* [CDLCOUNTERATTACK](#cdlcounterattack)
* [CDLDARKCLOUDCOVER](#cdldarkcloudcover)
* [CDLDOJI](#cdldoji)
* [CDLDOJISTAR](#cdldojistar)
* [CDLDRAGONFLYDOJI](#cdldragonflydoji)
* [CDLENGULFING](#cdlengulfing)
* [CDLEVENINGDOJISTAR](#cdleveningdojistar)
* [CDLEVENINGSTAR](#cdleveningstar)
* [CDLGAPSIDESIDEWHITE](#cdlgapsidesidewhite)
* [CDLGRAVESTONEDOJI](#cdlgravestonedoji)
* [CDLHAMMER](#cdlhammer)
* [CDLHANGINGMAN](#cdlhangingman)
* [CDLHARAMI](#cdlharami)
* [CDLHARAMICROSS](#cdlharamicross)
* [CDLHIGHWAVE](#cdlhighwave)
* [CDLHIKKAKE](#cdlhikkake)
* [CDLHIKKAKEMOD](#cdlhikkakemod)
* [CDLHOMINGPIGEON](#cdlhomingpigeon)
* [CDLIDENTICAL3CROWS](#cdlidentical3crows)
* [CDLINNECK](#cdlinneck)
* [CDLINVERTEDHAMMER](#cdlinvertedhammer)
* [CDLKICKING](#cdlkicking)
* [CDLKICKINGBYLENGTH](#cdlkickingbylength)
* [CDLLADDERBOTTOM](#cdlladderbottom)
* [CDLLONGLEGGEDDOJI](#cdllongleggeddoji)
* [CDLLONGLINE](#cdllongline)
* [CDLMARUBOZU](#cdlmarubozu)
* [CDLMATCHINGLOW](#cdlmatchinglow)
* [CDLMATHOLD](#cdlmathold)
* [CDLMORNINGDOJISTAR](#cdlmorningdojistar)
* [CDLMORNINGSTAR](#cdlmorningstar)
* [CDLONNECK](#cdlonneck)
* [CDLPIERCING](#cdlpiercing)
* [CDLRICKSHAWMAN](#cdlrickshawman)
* [CDLRISEFALL3METHODS](#cdlrisefall3methods)
* [CDLSEPARATINGLINES](#cdlseparatinglines)
* [CDLSHOOTINGSTAR](#cdlshootingstar)
* [CDLSHORTLINE](#cdlshortline)
* [CDLSPINNINGTOP](#cdlspinningtop)
* [CDLSTALLEDPATTERN](#cdlstalledpattern)
* [CDLSTICKSANDWICH](#cdlsticksandwich)
* [CDLTAKURI](#cdltakuri)
* [CDLTASUKIGAP](#cdltasukigap)
* [CDLTHRUSTING](#cdlthrusting)
* [CDLTRISTAR](#cdltristar)
* [CDLUNIQUE3RIVER](#cdlunique3river)
* [CDLUPSIDEGAP2CROWS](#cdlupsidegap2crows)
* [CDLXSIDEGAP3METHODS](#cdlxsidegap3methods)

#### Price Transform Functions

* [AVGPRICE](#avgprice)
* [MEDPRICE](#medprice)
* [TYPPRICE](#typprice)
* [WCLPRICE](#wclprice)

#### Statistic Functions Functions

* [BETA](#beta)
* [CORREL](#correl)
* [LINEARREG](#linearreg)
* [LINEARREG_ANGLE](#linearreg_angle)
* [LINEARREG_INTERCEPT](#linearreg_intercept)
* [LINEARREG_SLOPE](#linearreg_slope)
* [STDDEV](#stddev)
* [TSF](#tsf)
* [VAR](#var)

#### Volatility Indicators Functions

* [ATR](#atr)
* [NATR](#natr)
* [TRANGE](#trange)

#### Volume Indicators Functions

* [AD](#ad)
* [ADOSC](#adosc)
* [OBV](#obv)

### Cycle Indicators Functions

####  HT_DCPERIOD

▸ **HT_DCPERIOD**(`inReal`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1004](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1004)*

HT_DCPERIOD - Hilbert Transform - Dominant Cycle Period

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`inReal` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  HT_DCPHASE

▸ **HT_DCPHASE**(`inReal`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1014](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1014)*

HT_DCPHASE - Hilbert Transform - Dominant Cycle Phase

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`inReal` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  HT_PHASOR

▸ **HT_PHASOR**(`inReal`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1023](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1023)*

HT_PHASOR - Hilbert Transform - Phasor Components

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`inReal` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  HT_SINE

▸ **HT_SINE**(`inReal`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1033](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1033)*

HT_SINE - Hilbert Transform - SineWave

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`inReal` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  HT_TRENDMODE

▸ **HT_TRENDMODE**(`inReal`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1043](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1043)*

HT_TRENDMODE - Hilbert Transform - Trend vs Cycle Mode

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`inReal` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

### Math Operators Functions

####  ADD

▸ **ADD**(`inReal0`: number[], `inReal1`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:129](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L129)*

ADD - Vector Arithmetic Add

**Parameters:**

Name | Type |
------ | ------ |
`inReal0` | number[] |
`inReal1` | number[] |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

number[]

___

####  DIV

▸ **DIV**(`inReal0`: number[], `inReal1`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:140](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L140)*

DIV - Vector Arithmetic Div

**Parameters:**

Name | Type |
------ | ------ |
`inReal0` | number[] |
`inReal1` | number[] |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

number[]

___

####  MAX

▸ **MAX**(`inReal`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:150](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L150)*

MAX - Highest value over a specified period

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 30 | Time Period - Number of period = 30  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  MAXINDEX

▸ **MAXINDEX**(`inReal`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:160](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L160)*

MAXINDEX - Index of highest value over a specified period

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 30 | Time Period - Number of period = 30  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  MIN

▸ **MIN**(`inReal`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:170](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L170)*

MIN - Lowest value over a specified period

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 30 | Time Period - Number of period = 30  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  MININDEX

▸ **MININDEX**(`inReal`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:180](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L180)*

MININDEX - Index of lowest value over a specified period

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 30 | Time Period - Number of period = 30  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  MINMAX

▸ **MINMAX**(`inReal`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:189](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L189)*

MINMAX - Lowest and highest values over a specified period

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 30 | Time Period - Number of period = 30  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  MINMAXINDEX

▸ **MINMAXINDEX**(`inReal`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:199](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L199)*

MINMAXINDEX - Indexes of lowest and highest values over a specified period

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 30 | Time Period - Number of period = 30  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  MULT

▸ **MULT**(`inReal0`: number[], `inReal1`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:209](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L209)*

MULT - Vector Arithmetic Mult

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`inReal0` | number[] | - |
`inReal1` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  SUB

▸ **SUB**(`inReal0`: number[], `inReal1`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:219](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L219)*

SUB - Vector Arithmetic Subtraction

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`inReal0` | number[] | - |
`inReal1` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  SUM

▸ **SUM**(`inReal`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:228](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L228)*

SUM - Summation

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 30 | Time Period - Number of period = 30  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

### Math Transform Functions

####  ACOS

▸ **ACOS**(`inReal`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:237](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L237)*

ACOS - Vector Trigonometric ACos

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`inReal` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  ASIN

▸ **ASIN**(`inReal`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:246](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L246)*

ASIN - Vector Trigonometric ASin

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`inReal` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  ATAN

▸ **ATAN**(`inReal`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:255](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L255)*

ATAN - Vector Trigonometric ATan

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`inReal` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CEIL

▸ **CEIL**(`inReal`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:264](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L264)*

CEIL - Vector Ceil

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`inReal` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  COS

▸ **COS**(`inReal`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:273](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L273)*

COS - Vector Trigonometric Cos

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`inReal` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  COSH

▸ **COSH**(`inReal`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:281](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L281)*

COSH - Vector Trigonometric Cosh

**Parameters:**

Name | Type |
------ | ------ |
`inReal` | number[] |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  EXP

▸ **EXP**(`inReal`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:290](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L290)*

EXP - Vector Arithmetic Exp

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`inReal` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  FLOOR

▸ **FLOOR**(`inReal`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:300](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L300)*

FLOOR - Vector Floor

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`inReal` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  LN

▸ **LN**(`inReal`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:310](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L310)*

LN - Vector Log Natural

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`inReal` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  LOG10

▸ **LOG10**(`inReal`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:320](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L320)*

LOG10 - Vector Log10

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`inReal` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  SIN

▸ **SIN**(`inReal`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:330](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L330)*

SIN - Vector Trigonometric Sin

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`inReal` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  SINH

▸ **SINH**(`inReal`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:340](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L340)*

SINH - Vector Trigonometric Sinh

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`inReal` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  SQRT

▸ **SQRT**(`inReal`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:350](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L350)*

SQRT - Vector Square Root

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`inReal` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  TAN

▸ **TAN**(`inReal`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:360](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L360)*

TAN - Vector Trigonometric Tan

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`inReal` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  TANH

▸ **TANH**(`inReal`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:370](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L370)*

TANH - Vector Trigonometric Tanh

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`inReal` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

### Momentum Indicators Functions

####  ADX

▸ **ADX**(`high`: number[], `low`: number[], `close`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:624](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L624)*

ADX - Average Directional Movement Index

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`high` | number[] | - | - |
`low` | number[] | - | - |
`close` | number[] | - | - |
`optInTimePeriod` | number | 14 | Time Period - Number of period = 14  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  ADXR

▸ **ADXR**(`high`: number[], `low`: number[], `close`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:637](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L637)*

ADXR - Average Directional Movement Index Rating

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`high` | number[] | - | - |
`low` | number[] | - | - |
`close` | number[] | - | - |
`optInTimePeriod` | number | 14 | Time Period - Number of period = 14  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  APO

▸ **APO**(`inReal`: number[], `optInFastPeriod`: number, `optInSlowPeriod`: number, `optInMAType`: [MAType](#enums_index_matypemd)): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:650](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L650)*

APO - Absolute Price Oscillator

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInFastPeriod` | number | 12 | Fast Period - Number of period for the fast MA = 12 |
`optInSlowPeriod` | number | 26 | Slow Period - Number of period for the slow MA = 26 |
`optInMAType` | [MAType](#enums_index_matypemd) | 0 | MA Type - Type of Moving Average = 0  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  AROON

▸ **AROON**(`high`: number[], `low`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:662](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L662)*

AROON - Aroon

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`high` | number[] | - | - |
`low` | number[] | - | - |
`optInTimePeriod` | number | 14 | Time Period - Number of period = 14  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  AROONOSC

▸ **AROONOSC**(`high`: number[], `low`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:674](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L674)*

AROONOSC - Aroon Oscillator

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`high` | number[] | - | - |
`low` | number[] | - | - |
`optInTimePeriod` | number | 14 | Time Period - Number of period = 14  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  BOP

▸ **BOP**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:687](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L687)*

BOP - Balance Of Power

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CCI

▸ **CCI**(`high`: number[], `low`: number[], `close`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:700](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L700)*

CCI - Commodity Channel Index

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`high` | number[] | - | - |
`low` | number[] | - | - |
`close` | number[] | - | - |
`optInTimePeriod` | number | 14 | Time Period - Number of period = 14  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CMO

▸ **CMO**(`inReal`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:711](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L711)*

CMO - Chande Momentum Oscillator

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 14 | Time Period - Number of period = 14  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  DX

▸ **DX**(`high`: number[], `low`: number[], `close`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:724](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L724)*

DX - Directional Movement Index

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`high` | number[] | - | - |
`low` | number[] | - | - |
`close` | number[] | - | - |
`optInTimePeriod` | number | 14 | Time Period - Number of period = 14  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  MACD

▸ **MACD**(`inReal`: number[], `optInFastPeriod`: number, `optInSlowPeriod`: number, `optInSignalPeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:737](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L737)*

MACD - Moving Average Convergence/Divergence

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInFastPeriod` | number | 12 | Fast Period - Number of period for the fast MA = 12 |
`optInSlowPeriod` | number | 26 | Slow Period - Number of period for the slow MA = 26 |
`optInSignalPeriod` | number | 9 | Signal Period - Smoothing for the signal line (nb of period) = 9  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  MACDEXT

▸ **MACDEXT**(`inReal`: number[], `optInFastPeriod`: number, `optInFastMAType`: [MAType](#enums_index_matypemd), `optInSlowPeriod`: number, `optInSlowMAType`: [MAType](#enums_index_matypemd), `optInSignalPeriod`: number, `optInSignalMAType`: [MAType](#enums_index_matypemd)): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:753](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L753)*

MACDEXT - MACD with controllable MA type

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInFastPeriod` | number | 12 | Fast Period - Number of period for the fast MA = 12 |
`optInFastMAType` | [MAType](#enums_index_matypemd) | 0 | Fast MA - Type of Moving Average for fast MA = 0 |
`optInSlowPeriod` | number | 26 | Slow Period - Number of period for the slow MA = 26 |
`optInSlowMAType` | [MAType](#enums_index_matypemd) | 0 | Slow MA - Type of Moving Average for slow MA = 0 |
`optInSignalPeriod` | number | 9 | Signal Period - Smoothing for the signal line (nb of period) = 9 |
`optInSignalMAType` | [MAType](#enums_index_matypemd) | 0 | Signal MA - Type of Moving Average for signal line = 0  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  MACDFIX

▸ **MACDFIX**(`inReal`: number[], `optInSignalPeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:764](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L764)*

MACDFIX - Moving Average Convergence/Divergence Fix 12/26

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInSignalPeriod` | number | 9 | Signal Period - Smoothing for the signal line (nb of period) = 9  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  MFI

▸ **MFI**(`high`: number[], `low`: number[], `close`: number[], `volume`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:778](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L778)*

MFI - Money Flow Index

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`high` | number[] | - | - |
`low` | number[] | - | - |
`close` | number[] | - | - |
`volume` | number[] | - | - |
`optInTimePeriod` | number | 14 | Time Period - Number of period = 14  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  MINUS_DI

▸ **MINUS_DI**(`high`: number[], `low`: number[], `close`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:791](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L791)*

MINUS_DI - Minus Directional Indicator

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`high` | number[] | - | - |
`low` | number[] | - | - |
`close` | number[] | - | - |
`optInTimePeriod` | number | 14 | Time Period - Number of period = 14  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  MINUS_DM

▸ **MINUS_DM**(`high`: number[], `low`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:803](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L803)*

MINUS_DM - Minus Directional Movement

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`high` | number[] | - | - |
`low` | number[] | - | - |
`optInTimePeriod` | number | 14 | Time Period - Number of period = 14  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  MOM

▸ **MOM**(`inReal`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:814](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L814)*

MOM - Momentum

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 10 | Time Period - Number of period = 10  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  PLUS_DI

▸ **PLUS_DI**(`high`: number[], `low`: number[], `close`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:827](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L827)*

PLUS_DI - Plus Directional Indicator

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`high` | number[] | - | - |
`low` | number[] | - | - |
`close` | number[] | - | - |
`optInTimePeriod` | number | 14 | Time Period - Number of period = 14  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  PLUS_DM

▸ **PLUS_DM**(`high`: number[], `low`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:839](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L839)*

PLUS_DM - Plus Directional Movement

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`high` | number[] | - | - |
`low` | number[] | - | - |
`optInTimePeriod` | number | 14 | Time Period - Number of period = 14  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  PPO

▸ **PPO**(`inReal`: number[], `optInFastPeriod`: number, `optInSlowPeriod`: number, `optInMAType`: [MAType](#enums_index_matypemd)): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:852](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L852)*

PPO - Percentage Price Oscillator

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInFastPeriod` | number | 12 | Fast Period - Number of period for the fast MA = 12 |
`optInSlowPeriod` | number | 26 | Slow Period - Number of period for the slow MA = 26 |
`optInMAType` | [MAType](#enums_index_matypemd) | 0 | MA Type - Type of Moving Average = 0  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  ROC

▸ **ROC**(`inReal`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:863](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L863)*

ROC - Rate of change : ((price/prevPrice)-1)*100

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 10 | Time Period - Number of period = 10  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  ROCP

▸ **ROCP**(`inReal`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:874](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L874)*

ROCP - Rate of change Percentage: (price-prevPrice)/prevPrice

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 10 | Time Period - Number of period = 10  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  ROCR

▸ **ROCR**(`inReal`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:885](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L885)*

ROCR - Rate of change ratio: (price/prevPrice)

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 10 | Time Period - Number of period = 10  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  ROCR100

▸ **ROCR100**(`inReal`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:896](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L896)*

ROCR100 - Rate of change ratio 100 scale: (price/prevPrice)*100

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 10 | Time Period - Number of period = 10  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  RSI

▸ **RSI**(`inReal`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:907](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L907)*

RSI - Relative Strength Index

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 14 | Time Period - Number of period = 14  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  STOCH

▸ **STOCH**(`high`: number[], `low`: number[], `close`: number[], `optInFastK_Period`: number, `optInSlowK_Period`: number, `optInSlowK_MAType`: [MAType](#enums_index_matypemd), `optInSlowD_Period`: number, `optInSlowD_MAType`: [MAType](#enums_index_matypemd)): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:924](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L924)*

STOCH - Stochastic

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`high` | number[] | - | - |
`low` | number[] | - | - |
`close` | number[] | - | - |
`optInFastK_Period` | number | 5 | Fast-K Period - Time period for building the Fast-K line = 5 |
`optInSlowK_Period` | number | 3 | Slow-K Period - Smoothing for making the Slow-K line. Usually set to 3 = 3 |
`optInSlowK_MAType` | [MAType](#enums_index_matypemd) | 0 | Slow-K MA - Type of Moving Average for Slow-K = 0 |
`optInSlowD_Period` | number | 3 | Slow-D Period - Smoothing for making the Slow-D line = 3 |
`optInSlowD_MAType` | [MAType](#enums_index_matypemd) | 0 | Slow-D MA - Type of Moving Average for Slow-D = 0  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  STOCHF

▸ **STOCHF**(`high`: number[], `low`: number[], `close`: number[], `optInFastK_Period`: number, `optInFastD_Period`: number, `optInFastD_MAType`: [MAType](#enums_index_matypemd)): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:941](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L941)*

STOCHF - Stochastic Fast

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`high` | number[] | - | - |
`low` | number[] | - | - |
`close` | number[] | - | - |
`optInFastK_Period` | number | 5 | Fast-K Period - Time period for building the Fast-K line = 5 |
`optInFastD_Period` | number | 3 | Fast-D Period - Smoothing for making the Fast-D line. Usually set to 3 = 3 |
`optInFastD_MAType` | [MAType](#enums_index_matypemd) | 0 | Fast-D MA - Type of Moving Average for Fast-D = 0  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  STOCHRSI

▸ **STOCHRSI**(`inReal`: number[], `optInTimePeriod`: number, `optInFastK_Period`: number, `optInFastD_Period`: number, `optInFastD_MAType`: [MAType](#enums_index_matypemd)): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:955](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L955)*

STOCHRSI - Stochastic Relative Strength Index

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 14 | Time Period - Number of period = 14 |
`optInFastK_Period` | number | 5 | Fast-K Period - Time period for building the Fast-K line = 5 |
`optInFastD_Period` | number | 3 | Fast-D Period - Smoothing for making the Fast-D line. Usually set to 3 = 3 |
`optInFastD_MAType` | [MAType](#enums_index_matypemd) | 0 | Fast-D MA - Type of Moving Average for Fast-D = 0  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  TRIX

▸ **TRIX**(`inReal`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:966](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L966)*

TRIX - 1-day Rate-Of-Change (ROC) of a Triple Smooth EMA

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 30 | Time Period - Number of period = 30  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  ULTOSC

▸ **ULTOSC**(`high`: number[], `low`: number[], `close`: number[], `optInTimePeriod1`: number, `optInTimePeriod2`: number, `optInTimePeriod3`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:981](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L981)*

ULTOSC - Ultimate Oscillator

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`high` | number[] | - | - |
`low` | number[] | - | - |
`close` | number[] | - | - |
`optInTimePeriod1` | number | 7 | First Period - Number of bars for 1st period. = 7 |
`optInTimePeriod2` | number | 14 | Second Period - Number of bars fro 2nd period = 14 |
`optInTimePeriod3` | number | 28 | Third Period - Number of bars for 3rd period = 28  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  WILLR

▸ **WILLR**(`high`: number[], `low`: number[], `close`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:994](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L994)*

WILLR - Williams' %R

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`high` | number[] | - | - |
`low` | number[] | - | - |
`close` | number[] | - | - |
`optInTimePeriod` | number | 14 | Time Period - Number of period = 14  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

### Other Functions

####  execute

▸ **execute**(`execute_params`: [IExecute](#interfaces_index_iexecutemd), `results_callback`: function): *void*

*Defined in [index.ts:82](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L82)*

Execute ta-lib function

**Parameters:**

▪ **execute_params**: *[IExecute](#interfaces_index_iexecutemd)*

execution parameters

▪ **results_callback**: *function*

execution results callback

▸ (`err`: any, `results`: [IExecutionResult](#interfaces_index_iexecutionresultmd)‹object›): *void*

**Parameters:**

Name | Type |
------ | ------ |
`err` | any |
`results` | [IExecutionResult](#interfaces_index_iexecutionresultmd)‹object› |

**Returns:** *void*

___

####  execute_async

▸ **execute_async**(`execute_params`: [IExecute](#interfaces_index_iexecutemd)): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:86](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L86)*

**Parameters:**

Name | Type |
------ | ------ |
`execute_params` | [IExecute](#interfaces_index_iexecutemd) |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  explain

▸ **explain**(`function_name`: string): *[IExplainResult](#interfaces_index_iexplainresultmd)*

*Defined in [index.ts:53](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L53)*

explain function usage

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`function_name` | string | function name to explain  |

**Returns:** *[IExplainResult](#interfaces_index_iexplainresultmd)*

___

####  functions

▸ **functions**(): *[IExplainResult](#interfaces_index_iexplainresultmd)[]*

*Defined in [index.ts:60](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L60)*

List all functions

**Returns:** *[IExplainResult](#interfaces_index_iexplainresultmd)[]*

___

####  version

▸ **version**(): *string*

*Defined in [index.ts:12](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L12)*

Returns the version of ta-lib compiled

**Returns:** *string*

___

### Overlap Studies Functions

####  BBANDS

▸ **BBANDS**(`inReal`: number[], `optInTimePeriod`: number, `optInNbDevUp`: number, `optInNbDevDn`: number, `optInMAType`: [MAType](#enums_index_matypemd)): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:383](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L383)*

BBANDS - Bollinger Bands

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 5 | Time Period - Number of period = 5 |
`optInNbDevUp` | number | 2 | Deviations up - Deviation multiplier for upper band = 2 |
`optInNbDevDn` | number | 2 | Deviations down - Deviation multiplier for lower band = 2 |
`optInMAType` | [MAType](#enums_index_matypemd) | 0 | MA Type - Type of Moving Average = 0  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  DEMA

▸ **DEMA**(`inReal`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:394](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L394)*

DEMA - Double Exponential Moving Average

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 30 | Time Period - Number of period = 30  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  EMA

▸ **EMA**(`inReal`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:405](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L405)*

EMA - Exponential Moving Average

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 30 | Time Period - Number of period = 30  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  HT_TRENDLINE

▸ **HT_TRENDLINE**(`inReal`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:415](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L415)*

HT_TRENDLINE - Hilbert Transform - Instantaneous Trendline

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`inReal` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  KAMA

▸ **KAMA**(`inReal`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:426](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L426)*

KAMA - Kaufman Adaptive Moving Average

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 30 | Time Period - Number of period = 30  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  MA

▸ **MA**(`inReal`: number[], `optInTimePeriod`: number, `optInMAType`: [MAType](#enums_index_matypemd)): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:437](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L437)*

MA - Moving average

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 30 | Time Period - Number of period = 30 |
`optInMAType` | [MAType](#enums_index_matypemd) | 0 | MA Type - Type of Moving Average = 0  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  MAMA

▸ **MAMA**(`inReal`: number[], `optInFastLimit`: number, `optInSlowLimit`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:449](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L449)*

MAMA - MESA Adaptive Moving Average

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInFastLimit` | number | 0.5 | Fast Limit - Upper limit use in the adaptive algorithm = 0.5 |
`optInSlowLimit` | number | 0.05 | Slow Limit - Lower limit use in the adaptive algorithm = 0.05  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  MAVP

▸ **MAVP**(`inReal`: number[], `inPeriods`: number[], `optInMinPeriod`: number, `optInMaxPeriod`: number, `optInMAType`: [MAType](#enums_index_matypemd)): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:463](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L463)*

MAVP - Moving average with variable period

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`inPeriods` | number[] | - | - |
`optInMinPeriod` | number | 2 | Minimum Period - Value less than minimum will be changed to Minimum period = 2 |
`optInMaxPeriod` | number | 30 | Maximum Period - Value higher than maximum will be changed to Maximum period = 30 |
`optInMAType` | [MAType](#enums_index_matypemd) | 0 | MA Type - Type of Moving Average = 0  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  MIDPOINT

▸ **MIDPOINT**(`inReal`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:474](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L474)*

MIDPOINT - MidPoint over period

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 14 | Time Period - Number of period = 14  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  MIDPRICE

▸ **MIDPRICE**(`high`: number[], `low`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:486](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L486)*

MIDPRICE - Midpoint Price over period

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`high` | number[] | - | - |
`low` | number[] | - | - |
`optInTimePeriod` | number | 14 | Time Period - Number of period = 14  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  SAR

▸ **SAR**(`high`: number[], `low`: number[], `optInAcceleration`: number, `optInMaximum`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:499](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L499)*

SAR - Parabolic SAR

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`high` | number[] | - | - |
`low` | number[] | - | - |
`optInAcceleration` | number | 0.02 | Acceleration Factor - Acceleration Factor used up to the Maximum value = 0.02 |
`optInMaximum` | number | 0.2 | AF Maximum - Acceleration Factor Maximum value = 0.2  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  SAREXT

▸ **SAREXT**(`high`: number[], `low`: number[], `optInStartValue`: number, `optInOffsetOnReverse`: number, `optInAccelerationInitLong`: number, `optInAccelerationLong`: number, `optInAccelerationMaxLong`: number, `optInAccelerationInitShort`: number, `optInAccelerationShort`: number, `optInAccelerationMaxShort`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:517](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L517)*

SAREXT - Parabolic SAR - Extended

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`high` | number[] | - | - |
`low` | number[] | - | - |
`optInStartValue` | number | 0 | Start Value - Start value and direction. 0 for Auto, >0 for Long, <0 for Short = 0 |
`optInOffsetOnReverse` | number | 0 | Offset on Reverse - Percent offset added/removed to initial stop on short/long reversal = 0 |
`optInAccelerationInitLong` | number | 0.02 | AF Init Long - Acceleration Factor initial value for the Long direction = 0.02 |
`optInAccelerationLong` | number | 0.02 | AF Long - Acceleration Factor for the Long direction = 0.02 |
`optInAccelerationMaxLong` | number | 0.2 | AF Max Long - Acceleration Factor maximum value for the Long direction = 0.2 |
`optInAccelerationInitShort` | number | 0.02 | AF Init Short - Acceleration Factor initial value for the Short direction = 0.02 |
`optInAccelerationShort` | number | 0.02 | AF Short - Acceleration Factor for the Short direction = 0.02 |
`optInAccelerationMaxShort` | number | 0.2 | AF Max Short - Acceleration Factor maximum value for the Short direction = 0.2  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  SMA

▸ **SMA**(`inReal`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:528](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L528)*

SMA - Simple Moving Average

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 30 | Time Period - Number of period = 30  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  T3

▸ **T3**(`inReal`: number[], `optInTimePeriod`: number, `optInVFactor`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:540](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L540)*

T3 - Triple Exponential Moving Average

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 5 | Time Period - Number of period = 5 |
`optInVFactor` | number | 0.7 | Volume Factor - Volume Factor = 0.7  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  TEMA

▸ **TEMA**(`inReal`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:551](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L551)*

TEMA - Triple Exponential Moving Average

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 30 | Time Period - Number of period = 30  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  TRIMA

▸ **TRIMA**(`inReal`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:562](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L562)*

TRIMA - Triangular Moving Average

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 30 | Time Period - Number of period = 30  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  WMA

▸ **WMA**(`inReal`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:573](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L573)*

WMA - Weighted Moving Average

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 30 | Time Period - Number of period = 30  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

### Pattern Recognition Functions

####  CDL2CROWS

▸ **CDL2CROWS**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1095](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1095)*

CDL2CROWS - Two Crows

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDL3BLACKCROWS

▸ **CDL3BLACKCROWS**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1108](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1108)*

CDL3BLACKCROWS - Three Black Crows

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDL3INSIDE

▸ **CDL3INSIDE**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1121](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1121)*

CDL3INSIDE - Three Inside Up/Down

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDL3LINESTRIKE

▸ **CDL3LINESTRIKE**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1134](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1134)*

CDL3LINESTRIKE - Three-Line Strike

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDL3OUTSIDE

▸ **CDL3OUTSIDE**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1147](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1147)*

CDL3OUTSIDE - Three Outside Up/Down

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDL3STARSINSOUTH

▸ **CDL3STARSINSOUTH**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1160](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1160)*

CDL3STARSINSOUTH - Three Stars In The South

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDL3WHITESOLDIERS

▸ **CDL3WHITESOLDIERS**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1173](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1173)*

CDL3WHITESOLDIERS - Three Advancing White Soldiers

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLABANDONEDBABY

▸ **CDLABANDONEDBABY**(`open`: number[], `high`: number[], `low`: number[], `close`: number[], `optInPenetration`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1187](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1187)*

CDLABANDONEDBABY - Abandoned Baby

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`open` | number[] | - | - |
`high` | number[] | - | - |
`low` | number[] | - | - |
`close` | number[] | - | - |
`optInPenetration` | number | 0.3 | Penetration - Percentage of penetration of a candle within another candle = 0.3  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLADVANCEBLOCK

▸ **CDLADVANCEBLOCK**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1200](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1200)*

CDLADVANCEBLOCK - Advance Block

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLBELTHOLD

▸ **CDLBELTHOLD**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1213](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1213)*

CDLBELTHOLD - Belt-hold

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLBREAKAWAY

▸ **CDLBREAKAWAY**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1226](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1226)*

CDLBREAKAWAY - Breakaway

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLCLOSINGMARUBOZU

▸ **CDLCLOSINGMARUBOZU**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1239](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1239)*

CDLCLOSINGMARUBOZU - Closing Marubozu

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLCONCEALBABYSWALL

▸ **CDLCONCEALBABYSWALL**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1252](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1252)*

CDLCONCEALBABYSWALL - Concealing Baby Swallow

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLCOUNTERATTACK

▸ **CDLCOUNTERATTACK**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1265](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1265)*

CDLCOUNTERATTACK - Counterattack

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLDARKCLOUDCOVER

▸ **CDLDARKCLOUDCOVER**(`open`: number[], `high`: number[], `low`: number[], `close`: number[], `optInPenetration`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1279](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1279)*

CDLDARKCLOUDCOVER - Dark Cloud Cover

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`open` | number[] | - | - |
`high` | number[] | - | - |
`low` | number[] | - | - |
`close` | number[] | - | - |
`optInPenetration` | number | 0.5 | Penetration - Percentage of penetration of a candle within another candle = 0.5  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLDOJI

▸ **CDLDOJI**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1292](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1292)*

CDLDOJI - Doji

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLDOJISTAR

▸ **CDLDOJISTAR**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1305](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1305)*

CDLDOJISTAR - Doji Star

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLDRAGONFLYDOJI

▸ **CDLDRAGONFLYDOJI**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1318](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1318)*

CDLDRAGONFLYDOJI - Dragonfly Doji

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLENGULFING

▸ **CDLENGULFING**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1331](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1331)*

CDLENGULFING - Engulfing Pattern

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLEVENINGDOJISTAR

▸ **CDLEVENINGDOJISTAR**(`open`: number[], `high`: number[], `low`: number[], `close`: number[], `optInPenetration`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1344](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1344)*

CDLEVENINGDOJISTAR - Evening Doji Star

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`open` | number[] | - | - |
`high` | number[] | - | - |
`low` | number[] | - | - |
`close` | number[] | - | - |
`optInPenetration` | number | 0.3 | Penetration - Percentage of penetration of a candle within another candle = 0.3  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLEVENINGSTAR

▸ **CDLEVENINGSTAR**(`open`: number[], `high`: number[], `low`: number[], `close`: number[], `optInPenetration`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1358](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1358)*

CDLEVENINGSTAR - Evening Star

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`open` | number[] | - | - |
`high` | number[] | - | - |
`low` | number[] | - | - |
`close` | number[] | - | - |
`optInPenetration` | number | 0.3 | Penetration - Percentage of penetration of a candle within another candle = 0.3  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLGAPSIDESIDEWHITE

▸ **CDLGAPSIDESIDEWHITE**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1371](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1371)*

CDLGAPSIDESIDEWHITE - Up/Down-gap side-by-side white lines

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLGRAVESTONEDOJI

▸ **CDLGRAVESTONEDOJI**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1384](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1384)*

CDLGRAVESTONEDOJI - Gravestone Doji

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLHAMMER

▸ **CDLHAMMER**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1397](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1397)*

CDLHAMMER - Hammer

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLHANGINGMAN

▸ **CDLHANGINGMAN**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1409](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1409)*

CDLHANGINGMAN - Hanging Man

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLHARAMI

▸ **CDLHARAMI**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1421](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1421)*

CDLHARAMI - Harami Pattern

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLHARAMICROSS

▸ **CDLHARAMICROSS**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1433](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1433)*

CDLHARAMICROSS - Harami Cross Pattern

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLHIGHWAVE

▸ **CDLHIGHWAVE**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1445](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1445)*

CDLHIGHWAVE - High-Wave Candle

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLHIKKAKE

▸ **CDLHIKKAKE**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1458](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1458)*

CDLHIKKAKE - Hikkake Pattern

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLHIKKAKEMOD

▸ **CDLHIKKAKEMOD**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1470](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1470)*

CDLHIKKAKEMOD - Modified Hikkake Pattern

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLHOMINGPIGEON

▸ **CDLHOMINGPIGEON**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1483](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1483)*

CDLHOMINGPIGEON - Homing Pigeon

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLIDENTICAL3CROWS

▸ **CDLIDENTICAL3CROWS**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1495](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1495)*

CDLIDENTICAL3CROWS - Identical Three Crows

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLINNECK

▸ **CDLINNECK**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1507](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1507)*

CDLINNECK - In-Neck Pattern

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLINVERTEDHAMMER

▸ **CDLINVERTEDHAMMER**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1519](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1519)*

CDLINVERTEDHAMMER - Inverted Hammer

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLKICKING

▸ **CDLKICKING**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1531](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1531)*

CDLKICKING - Kicking

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLKICKINGBYLENGTH

▸ **CDLKICKINGBYLENGTH**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1543](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1543)*

CDLKICKINGBYLENGTH - Kicking - bull/bear determined by the longer marubozu

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLLADDERBOTTOM

▸ **CDLLADDERBOTTOM**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1555](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1555)*

CDLLADDERBOTTOM - Ladder Bottom

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLLONGLEGGEDDOJI

▸ **CDLLONGLEGGEDDOJI**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1567](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1567)*

CDLLONGLEGGEDDOJI - Long Legged Doji

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLLONGLINE

▸ **CDLLONGLINE**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1579](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1579)*

CDLLONGLINE - Long Line Candle

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLMARUBOZU

▸ **CDLMARUBOZU**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1591](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1591)*

CDLMARUBOZU - Marubozu

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLMATCHINGLOW

▸ **CDLMATCHINGLOW**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1603](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1603)*

CDLMATCHINGLOW - Matching Low

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLMATHOLD

▸ **CDLMATHOLD**(`open`: number[], `high`: number[], `low`: number[], `close`: number[], `optInPenetration`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1617](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1617)*

CDLMATHOLD - Mat Hold

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`open` | number[] | - | - |
`high` | number[] | - | - |
`low` | number[] | - | - |
`close` | number[] | - | - |
`optInPenetration` | number | 0.5 | Penetration - Percentage of penetration of a candle within another candle = 0.5  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLMORNINGDOJISTAR

▸ **CDLMORNINGDOJISTAR**(`open`: number[], `high`: number[], `low`: number[], `close`: number[], `optInPenetration`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1630](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1630)*

CDLMORNINGDOJISTAR - Morning Doji Star

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`open` | number[] | - | - |
`high` | number[] | - | - |
`low` | number[] | - | - |
`close` | number[] | - | - |
`optInPenetration` | number | 0.3 | Penetration - Percentage of penetration of a candle within another candle = 0.3  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLMORNINGSTAR

▸ **CDLMORNINGSTAR**(`open`: number[], `high`: number[], `low`: number[], `close`: number[], `optInPenetration`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1643](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1643)*

CDLMORNINGSTAR - Morning Star

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`open` | number[] | - | - |
`high` | number[] | - | - |
`low` | number[] | - | - |
`close` | number[] | - | - |
`optInPenetration` | number | 0.3 | Penetration - Percentage of penetration of a candle within another candle = 0.3  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLONNECK

▸ **CDLONNECK**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1655](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1655)*

CDLONNECK - On-Neck Pattern

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLPIERCING

▸ **CDLPIERCING**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1667](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1667)*

CDLPIERCING - Piercing Pattern

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLRICKSHAWMAN

▸ **CDLRICKSHAWMAN**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1679](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1679)*

CDLRICKSHAWMAN - Rickshaw Man

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLRISEFALL3METHODS

▸ **CDLRISEFALL3METHODS**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1691](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1691)*

CDLRISEFALL3METHODS - Rising/Falling Three Methods

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLSEPARATINGLINES

▸ **CDLSEPARATINGLINES**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1703](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1703)*

CDLSEPARATINGLINES - Separating Lines

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLSHOOTINGSTAR

▸ **CDLSHOOTINGSTAR**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1715](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1715)*

CDLSHOOTINGSTAR - Shooting Star

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLSHORTLINE

▸ **CDLSHORTLINE**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1727](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1727)*

CDLSHORTLINE - Short Line Candle

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLSPINNINGTOP

▸ **CDLSPINNINGTOP**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1739](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1739)*

CDLSPINNINGTOP - Spinning Top

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLSTALLEDPATTERN

▸ **CDLSTALLEDPATTERN**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1751](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1751)*

CDLSTALLEDPATTERN - Stalled Pattern

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLSTICKSANDWICH

▸ **CDLSTICKSANDWICH**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1763](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1763)*

CDLSTICKSANDWICH - Stick Sandwich

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLTAKURI

▸ **CDLTAKURI**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1775](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1775)*

CDLTAKURI - Takuri (Dragonfly Doji with very long lower shadow)

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLTASUKIGAP

▸ **CDLTASUKIGAP**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1787](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1787)*

CDLTASUKIGAP - Tasuki Gap

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLTHRUSTING

▸ **CDLTHRUSTING**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1799](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1799)*

CDLTHRUSTING - Thrusting Pattern

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLTRISTAR

▸ **CDLTRISTAR**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1811](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1811)*

CDLTRISTAR - Tristar Pattern

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLUNIQUE3RIVER

▸ **CDLUNIQUE3RIVER**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1823](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1823)*

CDLUNIQUE3RIVER - Unique 3 River

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLUPSIDEGAP2CROWS

▸ **CDLUPSIDEGAP2CROWS**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1835](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1835)*

CDLUPSIDEGAP2CROWS - Upside Gap Two Crows

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CDLXSIDEGAP3METHODS

▸ **CDLXSIDEGAP3METHODS**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1848](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1848)*

CDLXSIDEGAP3METHODS - Upside/Downside Gap Three Methods

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`open` | number[] | - |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

### Price Transform Functions

####  AVGPRICE

▸ **AVGPRICE**(`open`: number[], `high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1951](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1951)*

AVGPRICE - Average Price

**Parameters:**

Name | Type |
------ | ------ |
`open` | number[] |
`high` | number[] |
`low` | number[] |
`close` | number[] |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  MEDPRICE

▸ **MEDPRICE**(`high`: number[], `low`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1961](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1961)*

MEDPRICE - Median Price

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`high` | number[] | - |
`low` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  TYPPRICE

▸ **TYPPRICE**(`high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1969](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1969)*

TYPPRICE - Typical Price

**Parameters:**

Name | Type |
------ | ------ |
`high` | number[] |
`low` | number[] |
`close` | number[] |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  WCLPRICE

▸ **WCLPRICE**(`high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1977](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1977)*

WCLPRICE - Weighted Close Price

**Parameters:**

Name | Type |
------ | ------ |
`high` | number[] |
`low` | number[] |
`close` | number[] |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

### Statistic Functions Functions

####  BETA

▸ **BETA**(`inReal0`: number[], `inReal1`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1859](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1859)*

BETA - Beta

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal0` | number[] | - | - |
`inReal1` | number[] | - | - |
`optInTimePeriod` | number | 5 | Time Period - Number of period = 5  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  CORREL

▸ **CORREL**(`inReal0`: number[], `inReal1`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1870](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1870)*

CORREL - Pearson's Correlation Coefficient (r)

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal0` | number[] | - | - |
`inReal1` | number[] | - | - |
`optInTimePeriod` | number | 30 | Time Period - Number of period = 30  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  LINEARREG

▸ **LINEARREG**(`inReal`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1881](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1881)*

LINEARREG - Linear Regression

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 14 | Time Period - Number of period = 14  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  LINEARREG_ANGLE

▸ **LINEARREG_ANGLE**(`inReal`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1891](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1891)*

LINEARREG_ANGLE - Linear Regression Angle

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 14 | Time Period - Number of period = 14  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  LINEARREG_INTERCEPT

▸ **LINEARREG_INTERCEPT**(`inReal`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1901](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1901)*

LINEARREG_INTERCEPT - Linear Regression Intercept

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 14 | Time Period - Number of period = 14  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  LINEARREG_SLOPE

▸ **LINEARREG_SLOPE**(`inReal`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1912](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1912)*

LINEARREG_SLOPE - Linear Regression Slope

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 14 | Time Period - Number of period = 14  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  STDDEV

▸ **STDDEV**(`inReal`: number[], `optInTimePeriod`: number, `optInNbDev`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1923](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1923)*

STDDEV - Standard Deviation

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 5 | Time Period - Number of period = 5 |
`optInNbDev` | number | 1 | Deviations - Nb of deviations = 1  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  TSF

▸ **TSF**(`inReal`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1932](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1932)*

TSF - Time Series Forecast

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 14 | Time Period - Number of period = 14  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  VAR

▸ **VAR**(`inReal`: number[], `optInTimePeriod`: number, `optInNbDev`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1943](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1943)*

VAR - Variance

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`inReal` | number[] | - | - |
`optInTimePeriod` | number | 5 | Time Period - Number of period = 5 |
`optInNbDev` | number | 1 | Deviations - Nb of deviations = 1  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

### Volatility Indicators Functions

####  ATR

▸ **ATR**(`high`: number[], `low`: number[], `close`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:586](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L586)*

ATR - Average True Range

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`high` | number[] | - | - |
`low` | number[] | - | - |
`close` | number[] | - | - |
`optInTimePeriod` | number | 14 | Time Period - Number of period = 14  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  NATR

▸ **NATR**(`high`: number[], `low`: number[], `close`: number[], `optInTimePeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:599](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L599)*

NATR - Normalized Average True Range

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`high` | number[] | - | - |
`low` | number[] | - | - |
`close` | number[] | - | - |
`optInTimePeriod` | number | 14 | Time Period - Number of period = 14  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  TRANGE

▸ **TRANGE**(`high`: number[], `low`: number[], `close`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:611](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L611)*

TRANGE - True Range

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

### Volume Indicators Functions

####  AD

▸ **AD**(`high`: number[], `low`: number[], `close`: number[], `volume`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1056](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1056)*

AD - Chaikin A/D Line

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`high` | number[] | - |
`low` | number[] | - |
`close` | number[] | - |
`volume` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  ADOSC

▸ **ADOSC**(`high`: number[], `low`: number[], `close`: number[], `volume`: number[], `optInFastPeriod`: number, `optInSlowPeriod`: number): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1071](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1071)*

ADOSC - Chaikin A/D Oscillator

**Parameters:**

Name | Type | Default | Description |
------ | ------ | ------ | ------ |
`high` | number[] | - | - |
`low` | number[] | - | - |
`close` | number[] | - | - |
`volume` | number[] | - | - |
`optInFastPeriod` | number | 3 | Fast Period - Number of period for the fast MA = 3 |
`optInSlowPeriod` | number | 10 | Slow Period - Number of period for the slow MA = 10  |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

___

####  OBV

▸ **OBV**(`inReal`: number[], `volume`: number[]): *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*

*Defined in [index.ts:1082](https://github.com/drorgl/node-talib/blob/4c7d36b/typings/index.ts#L1082)*

OBV - On Balance Volume

**Parameters:**

Name | Type | Description |
------ | ------ | ------ |
`inReal` | number[] | - |
`volume` | number[] |   |

**Returns:** *Promise‹[IExecutionResult](#interfaces_index_iexecutionresultmd)‹object››*


<a name="single-pagemd"></a>

