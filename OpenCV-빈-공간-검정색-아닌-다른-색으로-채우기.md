`import cv2`

`import numpy as np`

1. 원하는 사이즈의 사각형을 만든다.
`img = np.zeros((200, 400, 3), np.uint8)`
height 200, width 400, border 3의 사각형이 만들어진다. 

2. 그 위에 색을 덮는다.
`color = tuple(reversed((255, 255, 255)))`
`img[:] = color`
rgb값을 넣어야 한다. 255, 255, 255는 흰 색이다.


[:]은 뭘까 생각했는데, `A slice of [:] means the entire list` 

즉 점의 리스트를 모두 저 색으로 채우겠다는 얘기
신기하고 놀라운 파이썬의 세계
