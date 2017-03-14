
<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<title>hello</title>
		<style>
			*{padding: 0;margin: 0;}
			a{text-decoration: none;}
			.box{overflow: hidden;}
			.box a{width: 25%;display: inline-block;float: left;background: pink;color: #fff;
			text-align: center;line-height: 30px;height: 30px;}
			.active{border-bottom: 1px solid blue;}
			.tit{display: none;color: #000;width: 80%;background: #fff;margin: 20px auto 0px;overflow: hidden;}
			.tit span{display: inline-block;width: 13%;text-align: center;float: left;color: gbrown;border-radius: 12px;
			margin-left: 1.6%;padding: 8px;margin-bottom: 5px;transition: 0.5s;box-sizing: border-box;border: 1px solid ivory;}
			.tit span:hover,.rbg{background: orangered;color: #fff;border: 1px solid transparent;}
			
		</style>
	</head>
	<body>
		<div class="box">
			<a href="#" class="active">one</a>
			<a href="#">two</a>
			<a href="#">three</a>
			<a href="#">four</a>
		</div>
		<div class="tit t1" style="display: block;">
			<span class="rbg">热门</span>
			<span>最新</span>
			<span>附近</span>
			<span>活动</span>
			<span>热门</span>
			<span>最新</span>
			<span>附近</span>
			<span>活动</span>
			<span>热门</span>
			<span>最新</span>
			<span>附近</span>
			<span>活动</span>
			<span>热门</span>
			<span>最新</span>
			<span>附近</span>
			<span>活动</span>
			<span>热门</span>
			<span>最新</span>
		</div>
		<div class="tit t2">page2</div>
		<div class="tit t3">page3</div>
		<div class="tit t4">page4</div>
		<script src="js/jquery-1.8.3.min.js"></script>
		<script>
			var box=$('.box');
			var a=$('.box a');
			var tit=$('.tit');
			for(var i=0;i<a.length;i++){
				(function(index){
					a[i].onclick=function(){
						for(var k=0;k<tit.length;k++){
							$(this).addClass('active').siblings().removeClass('active');
							tit[k].style.display='none';
						}
						$(this).addClass('active').siblings().removeClass('active');
							tit[index].style.display='block';
					}
				})(i)
			}
		</script>
	</body>
</html>
