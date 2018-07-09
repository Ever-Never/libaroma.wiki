## 9 库控件

libaroma库中已经封装好的一些控件，本章将介绍库中封装好的控件的使用.

### 9.1 ctl\_label

label相当于android的TextView,可以显示文本；

提供的api包括：

1.添加label到window中

```c
LIBAROMA_CONTROLP libaroma_ctl_label_valign(
  LIBAROMA_WINDOWP win, word id, const char * text,
  int x, int y, int w, int h,
  word color, byte fontid, byte size, dword flags, byte lineheight,
  byte valign
);
```

| type | para | 注释 |
| :---: | :---: | :---: |
| LIBAROMA\_WINDOWP | win | 所要添加到的window |
| word | id | control的id |
| cahr \* | text | 显示的文本 |
| int | x | control左上角x坐标（相对于window） |
| int | y | control左上角x坐标（相对于window） |
| int | w | control的宽度 |
| int | h | control的高度 |
| word | color | 文本颜色 |
| byte | fontid | 字体 |
| byte | size | 文本大小 |
| dword | flags | 文本样式 |
| byte | lineheight |  |
| byte | valign |  |

2.设置label显示的文本

```c
byte libaroma_ctl_label_set_text(
    LIBAROMA_CONTROLP ctl,const char * text,byte update);
```

3.设置label的背景颜色

```c
byte libaroma_ctl_label_set_bgcolor(
    LIBAROMA_CONTROLP ctl,word bgcolor, byte usebg,byte update);
```

4.设置文本颜色

```c
byte libaroma_ctl_label_set_color(
    LIBAROMA_CONTROLP ctl,word color,byte update);
```

5.设置文本样式

```c
byte libaroma_ctl_label_set_flags(
    LIBAROMA_CONTROLP ctl,dword flags,byte update);
```

6.设置字体

```c
byte libaroma_ctl_label_set_fontid(
    LIBAROMA_CONTROLP ctl,byte fontid,byte update);
```

7.设置字体大小

```c
byte libaroma_ctl_label_set_size(
    LIBAROMA_CONTROLP ctl,byte size,byte update);
```

#### window中添加一个label,并设置各种属性的demo

```c
LIBAROMA_WINDOWP create_label_window(voidp event_data)
{

    /*new window */
    LIBAROMA_WINDOWP win = libaroma_window(NULL, 0, 0, LIBAROMA_SIZE_FULL,
                                           LIBAROMA_SIZE_FULL); 
     /*
     create label and add to window
     */    
     LIBAROMA_CONTROLP control_label = libaroma_ctl_label_valign(win, 5,"wechat",60 + libaroma_px(40),202,libaroma_px(280),libaroma_px(50),RGB(B200FF),0x01,0x08,0,0,0);

     /*
     set font style
     */
     libaroma_ctl_label_set_flags(control_label,0x00,0x01);

     /*
     set text size
     */
     libaroma_ctl_label_set_size(control_label,0x09,0x01);

     /*
     set font
     */
     libaroma_ctl_label_set_fontid(control_label,0x00,0x01);

     /*
     set text color
     */
     libaroma_ctl_label_set_color(control_label,RGB(FF0000),0x01);

     /*
     set text
     */
     libaroma_ctl_label_set_text(control_label,"hello",0x01);

     /*
     set background color
     */
     libaroma_ctl_label_set_bgcolor(control_label,RGB(FFFF00), 0x01,0x01);

  return  win ;

}
```


