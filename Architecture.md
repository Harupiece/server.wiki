### 🧱 Architecure 이미지
<img src="https://user-images.githubusercontent.com/79621675/131830784-dab1b7eb-42da-4a6c-98ff-8a76dea052cf.png" width=750px/><br>

---
<details>
<summary> 📌젠킨스를 사용한 이유</summary>
<div markdown="1">
     
코드 변경사항을 주기적으로 빈번하게 merge 해야 하는데 나중에 merge를 하려고 하면 서로 다른 코드를 통합해야 하는 부분에서 어려움이 있었고, 그리고 서버에 MVP 기능을 만들고 배포 후 이제 각자 기능들을 추가하고 로컬에서 빌드 한 후 파일질라를 통해서 인스턴스에 배포해 주고 실행시키고 이러한 과정이 너무 불편했습니다. 그래서 젠킨스와 webhook을 통해 푸시가 되면 빌드 자동화와 배포자 동화를 통해서 개발 속도와 팀원들과 api에 대해서 직접 테스트해 볼 수 있도록 하여 오류를 찾아내기 위해서 사용했습니다.
</div>
</details>

<details>
<summary>  📌로드밸런스 쓰는 이유와 프로젝트에 적용한 이유.</summary>
<div markdown="1">   
    
저희가 배포 후 수정한 후 다시 빌드를 해야 하는 경우 아마 중간에 유저가 사용하고 있다면 서버 종료 시점부터 다시 실행될 경우까지 사용을 못 하는 불편함이 있을 거 같아서 무중단 배포를 위해 어떤 방법이 있을지 고민했습니다. 고민하면서 자료를 찾으면서 2가지 방법이 있었습니다.

그러던 중 저희는 두 번째 방법인 scale out을 선택했습니다. 왜냐하면 스트레스 테스트를 통해서 하나의 인스턴스를 나중에 처리능력을 위해서 sale up도 방법이지만 저희는 챌린지 상태 관리와 인증 관리를 해야 하는 부분이 있었습니다. 바로 챌린지를 신청한 후 도중 인원이 빠지면 인증 상태가 4명에서 3명으로 바뀌는 경우 인증 퍼센트를 변경하는 부분과 챌린지 예정 상태에서 -> 챌린지 진행 상태로 시간에 맞게 변경해 줘야 하는 서비스 로직이 있었습니다. 날짜는 지났는데 진행 예정에서 진행 중으로 바뀌지 않으면 굉장히 유저들에게 신뢰도가 떨어진다고 생각했습니다.이부분에서 스케줄러가 가장 중요하다고 생각했습니다.

저희의 서비스 중에서 인증을 하면 포인트를 얻게 되는 경우가 있는데 이 부분에서 스케줄러가 여러 개의 서버에서 돌아갈 경우 중복해서 데이터가 저장되는 경우가 생겼습니다. 그래서 스케줄러만 돌리는 서버를 따로 빼는 게 좋은 거 같다고 판단이 되었고, 또 테스트해본 결과 -Dschedule.mode=on 명령어를 통해서 스케줄러를 하나의 인스턴스에만 돌릴 수 있게 되었고, 포인트 중복 문제도 해결했습니다. 그래서 scale out 방법을 선택하였고, 또한 scale out을 통해서 저희가 공식 챌린지 이벤트 부분에서 아마 이벤트 기간에는 사람들이 몰릴 거라고 예상되기 때문에 트래픽 처리에도 도움이 된다고 생각해서 Nginx를 통해서 scaleout을 하는 방법을 사용했습니다.
</div>
</details>


<details>
<summary> ✔️ Nginx 도입시 스케줄러 이슈 해결</summary>
<div markdown="1">       

```java
public class Scheduler{

    private finalPostingRepositorypostingRepository;
    private static finalStringSCHEDULE_MODE =System.getProperty("schedule.mode");

		private boolean isNotScheduleMode() {
		
		        if (null != SCHEDULE_MODE && SCHEDULE_MODE.equals("on")) {
		            return false;
		        }
		        return true;
		
		    }
}

```
isNotScheduleMode 메서드 작성 .
```java
if (isNotScheduleMode()) {
    return;
}
```
각 스케줄러 메서드  내에 위의 코드 추가 .

젠킨스 스크립트 변경.
1번, 2번 인스턴스<br>
<img src="https://user-images.githubusercontent.com/79621675/131816746-f4cac625-895f-41db-b464-630565618b3c.png"/><br>
3번 인스턴스 <br>
<img src="https://user-images.githubusercontent.com/79621675/131816819-c2239c07-d882-4b2b-a97f-25ce1d5be229.png"/><br>
</div>
</details>

