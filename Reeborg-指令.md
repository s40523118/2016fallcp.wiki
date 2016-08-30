將機器人行走的 trace 樣式設為 thick, 樣式內定為 default, 若希望不留下 track 則設為 none

```
RUR.vis_robot.set_trace_style("thick") 
move()
```

定義函式, 且輸入變數為函式 (<a href="https://mdecourse.github.io/reeborg2016/reeborg.html?proglang=python-en&world=%7B%0A%20%20%22robots%22%3A%20%5B%0A%20%20%20%20%7B%0A%20%20%20%20%20%20%22x%22%3A%201%2C%0A%20%20%20%20%20%20%22y%22%3A%201%2C%0A%20%20%20%20%20%20%22tokens%22%3A%20%22infinite%22%2C%0A%20%20%20%20%20%20%22_prev_x%22%3A%201%2C%0A%20%20%20%20%20%20%22_prev_y%22%3A%201%2C%0A%20%20%20%20%20%20%22_prev_orientation%22%3A%200%2C%0A%20%20%20%20%20%20%22objects%22%3A%20%7B%7D%2C%0A%20%20%20%20%20%20%22_orientation%22%3A%200%0A%20%20%20%20%7D%0A%20%20%5D%2C%0A%20%20%22walls%22%3A%20%7B%0A%20%20%20%20%222%2C1%22%3A%20%5B%0A%20%20%20%20%20%20%22east%22%0A%20%20%20%20%5D%2C%0A%20%20%20%20%224%2C1%22%3A%20%5B%0A%20%20%20%20%20%20%22east%22%0A%20%20%20%20%5D%2C%0A%20%20%20%20%226%2C1%22%3A%20%5B%0A%20%20%20%20%20%20%22east%22%0A%20%20%20%20%5D%2C%0A%20%20%20%20%228%2C1%22%3A%20%5B%0A%20%20%20%20%20%20%22east%22%0A%20%20%20%20%5D%2C%0A%20%20%20%20%2210%2C1%22%3A%20%5B%0A%20%20%20%20%20%20%22east%22%0A%20%20%20%20%5D%2C%0A%20%20%20%20%2212%2C1%22%3A%20%5B%0A%20%20%20%20%20%20%22east%22%0A%20%20%20%20%5D%0A%20%20%7D%2C%0A%20%20%22goal%22%3A%20%7B%0A%20%20%20%20%22position%22%3A%20%7B%0A%20%20%20%20%20%20%22x%22%3A%2012%2C%0A%20%20%20%20%20%20%22y%22%3A%201%0A%20%20%20%20%7D%0A%20%20%7D%2C%0A%20%20%22small_tiles%22%3A%20false%2C%0A%20%20%22rows%22%3A%2012%2C%0A%20%20%22cols%22%3A%2014%0A%7D&editor=%23%20%E5%AE%9A%E7%BE%A9%20jump%20%E5%87%BD%E5%BC%8F%2C%20%E7%94%A8%E4%BE%86%E8%B7%B3%E8%BA%8D%E4%B8%80%E5%B1%A4%E9%9A%9C%E7%A4%99%0Adef%20jump()%3A%0A%20%20%20%20move()%0A%20%20%20%20turn_left()%0A%20%20%20%20move()%0A%20%20%20%20repeat(turn_left%2C%203)%0A%20%20%20%20move()%0A%20%20%20%20repeat(turn_left%2C%203)%0A%20%20%20%20move()%0A%20%20%20%20turn_left()%0A%0A%23%20%E5%AE%9A%E7%BE%A9%20repeat%20%E5%87%BD%E5%BC%8F%2C%20%E4%B8%94%E7%AC%AC1%E5%80%8B%E8%BC%B8%E5%85%A5%E8%AE%8A%E6%95%B8%E7%82%BA%E5%87%BD%E5%BC%8F%0Adef%20repeat(fun%2C%20num)%3A%0A%20%20%20%20for%20i%20in%20range(num)%3A%0A%20%20%20%20%20%20%20%20%23%20%E5%91%BC%E5%8F%AB%E8%BC%B8%E5%85%A5%E5%87%BD%E5%BC%8F%E5%9F%B7%E8%A1%8C%0A%20%20%20%20%20%20%20%20fun()%0A%0A%23%20%E7%84%A1%E9%9C%80%E6%80%9D%E8%80%83%2C%20%E5%BF%AB%E9%80%9F%E5%9F%B7%E8%A1%8C%E5%8B%95%E4%BD%9C%0Athink(0)%0A%23%20%E5%B0%87%20trace%20%E6%A0%BC%E5%BC%8F%E8%A8%AD%E7%82%BA%20thick%0ARUR.vis_robot.set_trace_style(%22thick%22)%0Arepeat(jump%2C%205)%0Amove()&library=">執行下列範例</a>):

```
# 定義 jump 函式, 用來跳躍一層障礙
def jump():
    move()
    turn_left()
    move()
    repeat(turn_left, 3)
    move()
    repeat(turn_left, 3)
    move()
    turn_left()

# 定義 repeat 函式, 且第1個輸入變數為函式
def repeat(fun, num):
    for i in range(num):
        # 呼叫輸入函式執行
        fun()

# 無需思考, 快速執行動作
think(0)
# 將 trace 格式設為 thick
RUR.vis_robot.set_trace_style("thick")
repeat(jump, 5)
move()
```

Python 物件導向簡介: http://reeborg.ca/docs/oop_py_en/

有關 verify() 函式, 以下為參考用的 Javascript 程式碼:

```
// English version - as it existed when this page was written
verify = function(test) {
    var reeborg, robots, world, tokens, orientation;
    var east, East, west, West, north, North, south, South;
    var js_test;
    east = East = RUR.EAST;
    west = West = RUR.WEST;
    north = North = RUR.NORTH;
    south = South = RUR.SOUTH;
    world = RUR.current_world;
    robots = world.robots;
    reeborg = robots[0];
    tokens = reeborg.tokens;
    orientation = reeborg.orientation;

    // if language is Python ... require spaces around logical operators to simplify
    js_test = test.replace(/ and /g, '&&');
    js_test = js_test.replace(/ or /g, '||');
    js_test = js_test.replace(/ not /g, '!');
    // True and False should not necessary to use ... but just in case
    js_test = js_test.replace(/False/g, 'false');
    js_test = js_test.replace(/True/g, 'true');

    if (eval(js_test)){
        return;
    }
    throw ReeborgError("Failed: <br>"+test);
};
```

建立機器人 robot: robot = UsedRobot(3, 5, 'E', 0), 在 x = 3, y = 5 的位置建立一個面向東方且沒有代幣的 robot

UsedRobot((x, y, orientation, tokens) 其中 (x, y) 為機器人所在座標, orientation 可以是 "E", "W", "S", "N" 其中之一, tokens 則是所攜帶的代幣個數.

假設利用 robot = UsedRobot(3, 5, 'E', 0) 建立機器人 robot, 則 robot 所在位置為 (robot.body.x, robot.body.y)

其他 robot 所具備的函式與屬性 (以 dir(robot) 取得):

```
robot = UsedRobot(3, 5, 'E', 0)
 
print(dir(robot))
```

得到下列結果, 表示 robot 可用的方法:

['__bases__', '__class__', '__delattr__', '__dict__', '__dir__', '__doc__', '__eq__', '__format__', '__ge__', '__getattribute__', '__gt__', '__hash__', '__init__', '__le__', '__lt__', '__module__', '__name__', '__ne__', '__new__', '__or__', '__repr__', '__setattr__', '__str__', '__subclasshook__', 'at_goal', 'body', 'build_wall', 'carries_object', 'front_is_clear', 'is_facing_north', 'move', 'object_here', 'put', 'right_is_clear', 'set_model', 'set_trace_color', 'set_trace_style', 'take', 'turn_left', 'wall_in_front', 'wall_on_right']

world 的格式為 .json

```
{
  "robots": [
    {
      "x": 1,
      "y": 1,
      "orientation": 0,
      "_prev_x": 1,
      "_prev_y": 1,
      "_prev_orientation": 0
    }
  ],
  "walls": {},
  "description": "",
  "small_tiles": false,
  "rows": 12,
  "cols": 14,
  "objects": {
    "3,1": {
      "token": 1
    }
  }
}
```

機器人只能往前走

move() 向前移動一步

機器人只能向左轉

turn_left() 向左轉

UsedRobot() 建立 robot

機器人可以感測前方與右方是否有障礙物

front_is_clear() 前方沒有障礙

right_is_clear() 右方沒有障礙

機器人可以知道是否面向北

is_facing_north() 面向北

done() 完成

put() 放下呼叫器

take() 拿起呼叫器

shape_here()

select_world() 選擇環境

token_here() 這裡有代幣

has_token() 有代幣

at_goal() 達陣

at_goal_orientation() 達陣時方位

build_wall() 築牆

think() 思考 0-10000 milliseconds

pause() 暫停

remove_robot() 除去 robot

repeat() 重複

side_view() 側視

top_view() 上視

write() 寫出

Reeborg 機器人<a href="http://www.cmsimply.com/get_page?heading=Reeborg%20%E6%A9%9F%E5%99%A8%E4%BA%BA">其他參考指令</a>