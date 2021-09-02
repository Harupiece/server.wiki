### 📷이미지
<details>
<summary> 이미지보기 </summary>
<div markdown="1">
     <img src="https://user-images.githubusercontent.com/79621675/131665034-0719e962-1d09-4165-bc81-9e3bf402f3bd.png" width=850px/>
</div>
</details>

---
### 🔍 주요 엔티티 설명
<details>
<summary> Member </summary>
<div markdown="1">
     회원가입, 로그인, 비밀번호 수정, 닉네임 수정, 이미지 수정
</div>
</details>

<details>
<summary> Challenge, ChallengeRecord </summary>
<div markdown="1">

<p>
     Challenge는 유저가 회원가입시에 챌린지를 개설할 때 사용됩니다. 
</p>
<p>
     ChallengeRecord 는 개설된 챌린지에 참여할시에 기록을 관리하기 위해서 만들었습니다. 
</p>
</div>
</details>

<details>
<summary> Posting, Certification </summary>
<div markdown="1">
<p>
Posting은 개설된 챌린지에 참여한 유저가 인증글을 올릴떄 사용되는 엔티티입니다. 
</p>
<p>
Certification은 유저가 인증글을 올렸을 때 다른유저들이 인증확인(응원하기)버튼을 누를경우 50%가되어 인증됬을경우 기록하기위해서 사용됩니다.  
</p>
</div>
</details>

<details>
<summary> Point, PointHistory </summary>
<div markdown="1">
<p>
Point는 유저가 인증글(Posting)의 인증이 50%가될경우라던지 챌린지를 완주한경우 포인트를 받게될 경우 포인트 점수를 관리하기위해 사용했습니다.
Point는 유저(Member)가 생설될경우 동시에 생성되게하기위해 OnetoOne의 관계를 가졌습니다.
</p>

<p>
PointHistory 는 포인트를 획득한 경로를 기록하기위해서 만들었습니다. 추후에 포인트를통해 소모하는 서비스를 만들경우를 대비해서 포인트의 사용여부를 관리하기위해서입니다.
</p>


</div>
</details>

<details>
<summary> ETC </summary>
<div markdown="1">
<p>
CategoryImage
</p> 
<p> 
ChatRoom, ChatMessage 
</p> 

</div>
</details>


