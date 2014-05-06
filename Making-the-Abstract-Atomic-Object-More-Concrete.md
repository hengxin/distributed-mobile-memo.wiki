## Overview
***
In the seminal paper _Sharing Memory Robustly in Message-Passing Systems_, the type of the simulated atomic object is theoretically abstract. In theory, it is just a placeholder (for instance, an integer) in memory. In practice, it may be in various types, such as image, video, text, file, folder. We assume (and provide) a **Key-Value Store** abstraction which offers functions for storing and retrieving values associated with unique keys.
***
## Key-Value Store (KVS)
We employ the following general and simple abstraction for KVS, which is provided in the PODC'11 paper _Robust Data Sharing with Key-Value Stores_:
> A KVS object is an associate array that allows storage and retrieval of _values_ associated with _keys_. 

A KVS supports four operations: put, get, list, and remove.
***
## Key-Value Store in Android Platform
The Android platform provides the _SharedPreferences_ APIs for you to manage a collection of key-value pairs. 
> A SharedPreferences object points to a file containing key-value pairs and provides simple methods to read and write them. 

You can find more details through [Saving Key-Value Sets](http://developer.android.com/training/basics/data-storage/shared-preferences.html).