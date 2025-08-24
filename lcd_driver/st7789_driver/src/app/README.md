# ST3375 LCD驱动应用层说明

## 输出文件
 - `*.elf` - 应用程序可执行文件
 - [*.ko](file:///linux/rk3576/pro_dirver/LCD_1.3/oled/build/spi_oled.ko) - 内核驱动模块文件
 - [*.dtbo](file:///linux/rk3576/pro_dirver/LCD_1.3/st3375/build/st3375.dtbo) - 设备树二进制overlay文件

## 应用层功能说明

### 主要功能
1. **LCD初始化** - 配置ST3375 LCD控制器
2. **图像显示** - 支持基本图形绘制和文本显示
3. **触摸屏测试** - 如果支持触摸功能
4. **性能测试** - 测试LCD显示性能

### 应用程序接口
- `st3375_test` - 主测试程序
- `lcd_draw` - 图形绘制工具
- `text_display` - 文本显示工具

## 运行说明
1. 将 [*.dtbo](file:///linux/rk3576/pro_dirver/LCD_1.3/st3375/build/st3375.dtbo) 文件复制到 `/boot/overlays/` 目录下。
2. 在 `/boot/config.txt` 文件中添加 `dtoverlay=st3375`。
3. 运行 `sudo insmod st3375.ko` 命令加载驱动程序。
4. 运行 `sudo ./test_app` 命令测试驱动程序。

## 应用层开发
```c
#include "st3375_api.h"

int main() {
    // 初始化LCD
    lcd_init();
    
    // 显示文本
    lcd_print(10, 10, "Hello ST3375!");
    
    // 绘制矩形
    lcd_draw_rect(50, 50, 100, 100, COLOR_RED);
    
    return 0;
}
```
### 编译方法
```bash
cd /linux/rk3576/pro_dirver/LCD_1.3/st3375/src/app
make