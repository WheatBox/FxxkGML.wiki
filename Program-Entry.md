## 程序入口 | Program Entry

---

## 在入口 cpp 文件中 | In entry cpp files

每一个入口文件都应至少有以下内容：

Each entry file should contain at least the following contents:

	#include <FxxkGML.h>

	void fgm_init() {
		
	}

	void fgm_main() {
		
	}

	void fgm_assistant(int assistant_index) {
		
	}

关于它们的具体作用，请见 [FxxkGML.h](https://github.com/WheatBox/FxxkGML/blob/main/FxxkGML/FxxkGML.h) 的注释

About their specific role, please check comments in [FxxkGML.h](https://github.com/WheatBox/FxxkGML/blob/main/FxxkGML/FxxkGML.h)

---

## 在 GameMaker 项目中 | In GameMaker Project

### 调用 FxxkGML DLL | Call FxxkGML DLL

首先，需要将 [FxxkGML_GM_API.gml](https://github.com/WheatBox/FxxkGML/blob/main/FxxkGML_GM_Project/scripts/FxxkGML_GM_API/FxxkGML_GM_API.gml) 导入你的项目中

Firstly, you need to import [FxxkGML_GM_API.gml](https://github.com/WheatBox/FxxkGML/blob/main/FxxkGML_GM_Project/scripts/FxxkGML_GM_API/FxxkGML_GM_API.gml) into your project

然后在要使用 FxxkGML 的物体(Object)中，加入这些：
	
	// 必要 | Necessary

	// 创建事件（或其它要执行 fgm_init() 的地方）：
	// Create Event((or other places where fgm_init() needs to be executed)):
	
	FxxkGML_Init(_dll_filename);
		// _dll_filename 处填写编译后的 FxxkGML DLL 的文件名
		// Fill in the file name of the compiled FxxkGML DLL in the _dll_filename field

#####

	// 可选 | Optional

	// 步事件 或 绘制事件（或其它要执行 fgm_main() 的地方）：
	// Step Event or Draw Event(or other places where fgm_main() needs to be executed):

	FxxkGML_Main();

#####

	// 可选 | Optional
	
	// 要执行 fgm_assistant(assistant_index) 的地方：
	// Places where fgm_assistant(assistant_index) needs to be executed:

	FxxkGML_Assistant(assistantIndex);
		// 此处的 assistantIndex 对应 fgm_assistant(assistant_index) 的 assistant_index
		// The assistantIndex here corresponds to fgm_assistant(assistant_index)

---

### 获取 DLL 内使用的 FxxkGML 版本
### Get FxxkGML version used in the DLL

	// 需要已经执行过 FxxkGML_Init(_dll_filename);
	// Need to have already executed FxxkGML_Init(_dll_filename);
	FxxkGML_GetVersion();

该函数会返回一个结构体：

This function will return a struct:
	
	{
		left : 版本号左边部分的数 | Number of part on the left side of the version number,
		mid : 版本号中间部分的数 | Number of part on the middle side of the version number,
		right : 版本号右边部分的数 | Number of part on the right side of the version number,
	}

例如 1.0.2 版会返回：

For example, 1.0.2 version will returns:

	{
		left : 1,
		mid : 0,
		right : 2,
	}

---

### 获取当前 FxxkGML_GM_API.gml 的版本
### Get the version of current FxxkGML_GM_API.gml

这有三个宏用以表示版本号

There are three macros to indicate the version number
	
	FGM_VERSION_LEFT
	FGM_VERSION_MID
	FGM_VERSION_RIGHT

你可以在 FxxkGML_GM_API.gml 开头三行看到

You can see them in the first three lines of FxxkGML_GM_API.gml
