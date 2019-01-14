# 1. Create Project.
Maven -> Check Create from archetype -> Select org.apache.maven.archetypes:maven-archetype-webapp -> Click Next

Input GroupId, ArtifactId -> Click Next -> Click Next

Input Project name -> Next

#2. Config pom.xml.

예시 : https://github.com/whiteratsjh/dlog/blob/master/pom.xml

#3. src 복사 붙여넣기

#4. Tomcat 설정
Run -> Edit Configuration -> 좌측상단 + 표시 클릭 -> Tomcat Server -> Local
Deployment Tab 선택 -> + 클릭해서 Artifact 선택 -> {project name}:war exploded 선택 -> 하단에 Application context / 로 수정 -> OK

#5. Project Structure > Artifacts
=> 하단 manifest Create

#6. Run
