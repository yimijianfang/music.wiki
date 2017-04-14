依赖于jQuery库
<script src="jquery.js"></script>
<script src="music.js"></script>
`$(function(){
    $.music({
    type:2,//类型  1无gif 2有
    x:"right",//X轴
    y:"top",//Y轴
    autoplay:true,//是否自动播放
    loop:true,//是否循环播放
    restore:false,//暂停后音符是否恢复原位
    volume:0.5//音量 范围0.0-1.0
})`