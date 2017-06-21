It's confusing to map the lib filename to Visual C++'s internal version.

*Because the lib file is used by a newbie who even does NOT know "internal version"*


	#if _MSC_VER == 1400 // Visual C++ 2005
	#    ifdef _DEBUG
	#        pragma comment(lib, "yagevc8d.lib")
	#    else
	#        pragma comment(lib, "yagevc8.lib")
	#    endif
	#elif _MSC_VER == 1500 // Visual C++ 2008
	#    ifdef _DEBUG
	#        pragma comment(lib, "yagevc9d.lib")
	#    else
	#        pragma comment(lib, "yagevc9.lib")
	#    endif
	#elif _MSC_VER == 1600 // Visual C++ 2010
	#    ifdef _DEBUG
	#        pragma comment(lib, "yagevc10d.lib")
	#    else
	#        pragma comment(lib, "yagevc10.lib")
	#    endif
	#elif _MSC_VER == 1700 // Visual C++ 2012
	#    ifdef _DEBUG
	#        pragma comment(lib, "yagevc11d.lib")
	#    else
	#        pragma comment(lib, "yagevc11.lib")
	#    endif
	#elif _MSC_VER == 1800 // Visual C++ 2013
	#    ifdef _DEBUG
	#        pragma comment(lib, "yagevc12d.lib")
	#    else
	#        pragma comment(lib, "yagevc12.lib")
	#    endif
	#elif _MSC_VER == 1900 // Visual C++ 2015 RC
	#    ifdef _DEBUG
	#        pragma comment(lib, "yagevc14d.lib")
	#    else
	#        pragma comment(lib, "yagevc14.lib")
	#    endif
	#elif _MSC_VER == 1910 // Visual C++ 2017
	#    ifdef _DEBUG
	#        pragma comment(lib, "yagevc15d.lib")
	#    else
	#        pragma comment(lib, "yagevc15.lib")
