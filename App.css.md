•	Line :

•	Line :

•	Line :

•	Line :

•	Line :

•	Line :

•	Line :

•	Line :

•	Line :

•	Line :

•	Line :

•	Line :

•	Line :

•	Line :

•	Line :

•	Line :

•	Line :

•	Line :

•	Line :

•	Line :

•	Line :

•	Line :

•	Line :

•	Line :

•	Line :

•	Line :

•	Line :

•	Line :

•	Line :

```css
1 @import url("https://fonts.googleapis.com/css2?family=Unbounded&display=swap");

3 * {
4  box-sizing: border-box;
5  margin: 0;
6  padding: 0;
7  font-family: "Unbounded", cursive;
8 }

10 body {
11 overflow-x: hidden;
12 }

14 .bg_img {
15  width: 100%;
16  min-height: 100vh;
17  background: url(images/bg.jpg) no-repeat center center/cover;
18  display: flex;
19  justify-content: center;
20  align-items: center;
21  flex-direction: column;
22  color: #fff;
23 }

24 .input {
25  background-color: rgba(255, 255, 255, 0.75);
26 }

28 .group {
29  display: flex;
30  gap: 10px;
31  align-items: center;
32  margin: 1rem 0;
33 }

35 .city {
36 margin-top: 2rem;
37 }

39 .city,
40 .temp {
41  font-size: 3rem;
42 }

44 .box_container {
45  margin-top: 2rem;
46  display: flex;
47  align-items: center;
48  justify-content: center;
49  gap: 25px;
50 }

52 .box {
53 padding: 1rem;
54  border-radius: 12px;
55  background-color: rgba(0, 0, 0, 0.75);
56  width: 220px;
57  text-align: center;
58  display: flex;
59  flex-direction: column;
60  gap: 10px;
61  transition: transform 0.2s;
62 }

64 .box:hover {
65  transform: scale(1.1);
66 }

68 @media only screen and (max-width: 730px) {
69  .bg_img {
70    padding: 2rem 0;
71  }

73  .box_container {
74    flex-direction: column;
75  }

77  .box,
78  .input {
79    width: 70vw;
80  }
81 }
```