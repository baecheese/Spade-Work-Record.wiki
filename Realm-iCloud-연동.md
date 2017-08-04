Facebook Realm 사용자 그룹에 질문을 달았더니, 관계자 분께서 답변을 달아주셨다.

--------

<답변 내용>

default Realm 경로를 따로 수정하지 않으셨다면 iCloud 백업 폴더인 Documents 폴더에 Realm 데이터가 저장된 default.realm 파일이 위치합니다. 따라서 iCloud 기능을 활성화해서 iCloud가 Documents 폴더를 백업할 때 default.realm 파일도 함께 iCloud 백업됩니다. 같은 유저라면 다른 폰이나 같은 폰에서 iCloud 백업을 가져올 수 있고, Realm에 저장된 데이터 역시 복구됩니다.

유사한 질문에 대한 대답은 아래 링크를 참고해 주세요.
https://github.com/realm/realm-cocoa/issues/2932
http://stackoverflow.com/.../backup-realm-to-icloud-drive

혹시 iCloud 백업에 대해 더 알고 싶으시면 아래 링크를 참고해 주세요.
https://support.apple.com/en-us/HT203977

더 자세한 답변이 필요하시면 답글이나 메시지 혹은 kr@realm.io 메일로 알려주세요.