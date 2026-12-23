<button id="b" onclick="typ=[[0,0,0,0,0,0],[0,0,0,0,0,0],[0,0,0,0,0,0],[0,0,0,0,0,0],[0,0,0,0,0,0],[0,0,0,0,0,0]],mons=[],rt=100,level=3,po=0;itv=setInterval(draw,50);document.getElementById('b').disabled=true">开始游戏</button><br>
<div style="width:300px"><span id="p">0</span><span id="q" style="float:right">0</span><br><canvas id="c" width="300" height="300" style="border:1px solid #000"></canvas></div>
<script>
    const cvs=document.getElementById("c"),c=cvs.getContext("2d"),f=[1,0,-1,0]
    let typ,mons,rt,level,po,itv
    function cms(){mons.push([0,0]);rt=1000000}
    function get(i,j){
    if(i==0||j==0||i==7||j==7)return -1;
    let a=i*i+2,b=j*j+1,c=1
    for(let k=0;k!=(i+j)%6+5;k++){a=(a+b+c+k)%37;b=(a+b+c+k)%37;c=(a+b+c+k)%37}
    return c
    }
    function move(a){
    let i=mons[a][0],j=mons[a][1]
    if(typ[i][j])typ[i][j]=Math.floor(typ[i][j]);
    if(typ[i][j]){mons.splice(a,1);typ[i][j]--;return 1}
    if(i==5)if(j==5){clearInterval(itv);document.getElementById('b').disabled=false;return 0}
    if(i==5){mons[a][1]+=0.0625;return 0}
    if(j==5){mons[a][0]+=0.0625;return 0}
    if((i+j)%2==0){
    i++;j++;if((get(i,j))%4==1)mons[a][1]+=0.0625;else if((get(i,j))%4==2)mons[a][0]+=0.0625
    else {mons[a][Math.round(Math.random())]+=0.0625}
    }else{
    i++;if((get(i,j))%4==3)mons[a][1]+=0.0625;else{i--;j++;if((get(i,j))%4==0)mons[a][0]+=0.0625;else mons[a][Math.round(Math.random())]+=0.0625}
    }return 0}
    function draw(){
    cvs.width=cvs.width
    for(let i=1;i!=6;i++)for(let j=1;j!=6;j++){if((i+j)%2==0){c.moveTo(i*50,j*50);c.lineTo(i*50+50*f[get(i,j)%4],j*50+50*f[(get(i,j)+1)%4])}}
    for(let i=0;i!=6;i++)for(let j=0;j!=6;j++){
    if(typ[i][j]!=Math.floor(typ[i][j]))typ[i][j]+=0.0625
    if(Math.floor(typ[i][j])==0){c.strokeRect(i*50+25-13*typ[i][j],j*50+25-13*typ[i][j],24*typ[i][j],24*typ[i][j])}
    if(Math.floor(typ[i][j])==1){c.strokeRect(i*50+12,j*50+12,24,24);c.moveTo(i*50+12,j*50+12);c.lineTo(i*50+12+24*(typ[i][j]-1),j*50+12+24*(typ[i][j]-1))}
    if(Math.floor(typ[i][j])==2||typ[i][j]==3){c.strokeRect(i*50+12,j*50+12,24,24);c.moveTo(i*50+12,j*50+12);c.lineTo(i*50+36,j*50+36);c.moveTo(i*50+12,j*50+36);c.lineTo(i*50+12+24*(typ[i][j]-2),j*50+36-24*(typ[i][j]-2));}
    }
    for(let i=0;mons[i];i++){c.strokeRect(mons[i][0]*50+12,mons[i][1]*50+12,24,24)}
    for(let i=0;mons[i];i++)if(mons[i][0]!=Math.floor(mons[i][0]))mons[i][0]+=0.0625;else if(mons[i][1]!=Math.floor(mons[i][1]))mons[i][1]+=0.0625;else if(move(i))i--
    if(rt==0){for(let i=0;i!=level;i++)setTimeout(cms,500*i);level+=2}
    else if(Math.max(rt,30*level)==rt)if(!mons[0])rt=30*level
    rt--
    document.getElementById("p").innerHTML=po;po+=0.0625
    document.getElementById("q").innerHTML=level
    c.stroke()
    }
    function click(e){
    const r=cvs.getBoundingClientRect()
    const x=Math.floor((e.clientX-r.left)/50)
    const y=Math.floor((e.clientY-r.top)/50)
    if(Math.max(po,3+Math.floor(typ[x][y]))==po){typ[x][y]+=0.0625;po-=3+Math.floor(typ[x][y])}
    }
    cvs.addEventListener('click',click)
</script>
