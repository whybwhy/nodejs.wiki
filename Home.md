[webstorm + node.js + express](http://freeprog.tistory.com/161)

Forever node.js
    
    $sudo npm install forever -g
    $forever start jinx.js
    $forever stop jinx.js
    $forever list
    $forever stop 0
    $forever stopall
    $forever start -a -l jinx.log jinx.js // 절대경로 권장, -a append -l 로그파일위치 지정
