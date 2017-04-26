```c++
#include "stdafx.h"

#include <sstream>
using namespace std;


int _tmain(int argc, _TCHAR* argv[]){

	//ScreenCapture sc = ScreenCapture();
	//sc.capture();
	setlocale(LC_ALL, "");
	char* filename = "C:\\Users\\2172980000804\\Desktop\\new 3.txt";
	ifstream textfile = ifstream(filename, ios::in|ios::binary|ios::ate);
	char* buffer;
	if(textfile.is_open()){
		long size = (long)textfile.tellg();
		cout << "size : " << size << endl;
		buffer = new char[size];
		textfile.seekg(0, ios::beg);
		textfile.read(buffer, size);
		textfile.close();
	} else {
		wcerr << L"打开文件失败" << endl;
	}
	if(buffer){
		DWORD dBufSize=MultiByteToWideChar(CP_UTF8, 0, buffer, strlen(buffer), NULL, 0);  
		cout << "d buf size : " << dBufSize << endl;
		WCHAR* wstr = new WCHAR[dBufSize];
		wmemset(wstr, 0, dBufSize);
		//进行转换  
		int nRet=MultiByteToWideChar(CP_UTF8, 0, buffer, strlen(buffer), wstr, dBufSize);
		if(nRet > 0){
			wcout << L"转换成功";
			cout << endl;
			cout << "------------" << endl;
			for(int i = 0;i < 10; i++){
				printf("%s", wstr[i]);
			}
			cout << "-------------" << endl;
		} else {
			wcout << L"转换失败" << endl;
		}
	}
	system("pause");
	return 0;
};
```
```c++
#include "stdafx.h"

using namespace std;

bool moveMouseTo(int x, int y){
	SetCursorPos(x, y);
	return true;
}



void moveMouse(int x, int y){
	double fScreenWidth    = GetSystemMetrics( SM_CXSCREEN )-1;  
	double fScreenHeight  = GetSystemMetrics( SM_CYSCREEN )-1; 
	double fx = x*(65535.0f/fScreenWidth);
	double fy = y*(65535.0f/fScreenHeight);
	INPUT move = INPUT();
	move.type = INPUT_MOUSE;
	move.mi.dwFlags = MOUSEEVENTF_MOVE | MOUSEEVENTF_ABSOLUTE;
	move.mi.dx = (long)fx;
	move.mi.dy = (long)fy;
	SendInput(1, &move, sizeof(move));
}

void mouseLeftClick(){
	INPUT input = INPUT();
	input.type = INPUT_MOUSE;
	input.mi.dwFlags = MOUSEEVENTF_LEFTDOWN;
	SendInput(1, &input, sizeof(input));
	Sleep(50);
	input.mi.dwFlags = MOUSEEVENTF_LEFTUP;
	SendInput(1, &input, sizeof(input));
}

void slideMouse(int targetX, int targetY){
	
	POINT cursorPos = POINT();
	GetCursorPos(&cursorPos); 
	int moveX = targetX - cursorPos.x;
	int moveY = targetY - cursorPos.y;
	int step = 80;
	for(int i = 0; i <= step; i++) {
		int x = cursorPos.x + moveX * i / step;
		int y = cursorPos.y + moveY * i / step;
		moveMouse(x, y);
		Sleep(10); 
	}
}

int s_tmain(int argc, _TCHAR* argv[])
{
	//Notepad
	setlocale(LC_ALL, "");
	HWND currentWin = GetForegroundWindow();
	ShowWindow(currentWin, SW_MINIMIZE);
	Sleep(100);

	HWND np = FindWindowA("Notepad", 0);
	SetWindowTextA(np, "I am testing");
	ShowWindow(np, SW_SHOWNORMAL);
	RECT* rect = new RECT();
	GetWindowRect(np, rect);

	cout << "left: " << rect->left 
		<< " right: " << rect->right 
		<< " top: " << rect->top 
		<< " bottom: " << rect->bottom << endl;

	long winX = rect->left;
	long winY = rect->top;

	long bottonFileOffsetX = 41;
	long bottonFileOffsetY = 41;

	long bottonExitOffsetX = 80;
	long bottonExitOffsetY = 210;
	
	slideMouse(winX + bottonFileOffsetX, winY + bottonFileOffsetY);
	mouseLeftClick();
	slideMouse(winX + bottonExitOffsetX, winY + bottonExitOffsetY);
	mouseLeftClick();
	
	system("pause");
	return 0;
}
```
```
#include "stdafx.h"
#include "ScreenCapture.h"

using namespace std;

ScreenCapture::ScreenCapture(void)
{
}


ScreenCapture::~ScreenCapture(void)
{
}

void ScreenCapture::capture() {
	WCHAR* filename = L"screen.bmp";
	WORD BitCount = 32;

	cout << "I am called. " << endl;
	HWND np = FindWindowA("Notepad", 0);
	SetWindowTextA(np, "I am testing");
	ShowWindow(np, SW_SHOWNORMAL);
	RECT* rect = new RECT();
	GetWindowRect(np, rect);

	HBITMAP hBitmap;  
    // 显示器屏幕DC  
    HDC hScreenDC = CreateDC(L"DISPLAY", NULL, NULL, NULL);  
    HDC hmemDC = CreateCompatibleDC(hScreenDC);  
    // 显示器屏幕的宽和高  
    //int ScreenWidth = GetDeviceCaps(hScreenDC, HORZRES);  
    //int ScreenHeight = GetDeviceCaps(hScreenDC, VERTRES);
    // 旧的BITMAP，用于与所需截取的位置交换  
    HBITMAP hOldBM;  
    // 保存位图数据  
    PVOID lpvpxldata;  
    // 截屏获取的长宽及起点  
    INT ixStart;  
    INT iyStart;  
    INT iX;  
    INT iY;  
    // 位图数据大小  
    DWORD dwBitmapArraySize;  
    // 几个大小  
    DWORD nBitsOffset;  
    DWORD lImageSize ;  
    DWORD lFileSize ;  
    // 位图信息头  
    BITMAPINFO bmInfo;  
    // 位图文件头  
    BITMAPFILEHEADER bmFileHeader;  
    // 写文件用  
    HANDLE hbmfile;  
    DWORD dwWritten;  
  
    // 如果LPRECT 为NULL 截取整个屏幕  
    if(rect == NULL)  
    {  
        return; 
    }  
    else  
    {  
        ixStart = rect->left;  
        iyStart = rect->top;  
        iX = rect->right - rect->left;  
        iY = rect->bottom - rect->top;  
    }  
    // 创建BTIMAP  
    hBitmap = CreateCompatibleBitmap(hScreenDC, iX, iY);  
    // 将BITMAP选择入内存DC。  
    hOldBM = (HBITMAP)SelectObject(hmemDC, hBitmap);  
    // BitBlt屏幕DC到内存DC，根据所需截取的获取设置参数  
    BitBlt(hmemDC, 0, 0, iX, iY, hScreenDC, ixStart, iyStart, SRCCOPY);  
    // 将旧的BITMAP对象选择回内存DC，返回值为被替换的对象，既所截取的位图  
    hBitmap = (HBITMAP)SelectObject(hmemDC, hOldBM);  
    if(filename == NULL)  
    {  
        DeleteDC( hScreenDC);  
        DeleteDC(hmemDC);  
    }  
    // 为位图数据申请内存空间  
    dwBitmapArraySize = ((((iX*32) + 31) & ~31)>> 3)* iY;  
    lpvpxldata = HeapAlloc(GetProcessHeap(),HEAP_NO_SERIALIZE,dwBitmapArraySize);  
    ZeroMemory(lpvpxldata,dwBitmapArraySize);  
  
    // 添充 BITMAPINFO 结构  
    ZeroMemory(&bmInfo,sizeof(BITMAPINFO));  
    bmInfo.bmiHeader.biSize = sizeof(BITMAPINFOHEADER);  
    bmInfo.bmiHeader.biWidth = iX;  
    bmInfo.bmiHeader.biHeight = iY;  
    bmInfo.bmiHeader.biPlanes = 1;  
    bmInfo.bmiHeader.biBitCount = BitCount;  
    bmInfo.bmiHeader.biCompression = BI_RGB;  
  
    // 添充 BITMAPFILEHEADER 结构  
    ZeroMemory(&bmFileHeader,sizeof(BITMAPFILEHEADER));  
    nBitsOffset = sizeof(BITMAPFILEHEADER) + bmInfo.bmiHeader.biSize;  
    lImageSize =  
        ((((bmInfo.bmiHeader.biWidth * bmInfo.bmiHeader.biBitCount) + 31) & ~31)>> 3)  
        * bmInfo.bmiHeader.biHeight;  
    lFileSize = nBitsOffset + lImageSize;  
    bmFileHeader.bfType = 'B'+('M'<<8);  
    bmFileHeader.bfSize = lFileSize;  
    bmFileHeader.bfOffBits = nBitsOffset;  
  
    // 获取DIB用于写入到文件  
    GetDIBits(hmemDC, hBitmap, 0, bmInfo.bmiHeader.biHeight,  
        lpvpxldata, &bmInfo, DIB_RGB_COLORS);  
    // 写文件  
    hbmfile = CreateFile(filename,  
        GENERIC_WRITE,  
        FILE_SHARE_WRITE,  
        NULL,  
        CREATE_ALWAYS,  
        FILE_ATTRIBUTE_NORMAL,  
        NULL);  
  
    if(hbmfile == INVALID_HANDLE_VALUE)  
    {  
        MessageBox(NULL,L"create file error", L"error", MB_OK);  
    }  
  
    WriteFile(hbmfile,&bmFileHeader,sizeof(BITMAPFILEHEADER),&dwWritten,NULL);  
    WriteFile(hbmfile,&bmInfo,sizeof(BITMAPINFO),&dwWritten,NULL);  
    WriteFile(hbmfile,lpvpxldata,lImageSize,&dwWritten,NULL);  
    CloseHandle(hbmfile);  
  
    // 释放内存，清除不同的DC。  
    // 这里没有删除BITMAP对象，需在显示完成后删除  
    ReleaseDC(0, hScreenDC);  
    DeleteDC(hmemDC);     
    //return hBitmap;  



}

```

