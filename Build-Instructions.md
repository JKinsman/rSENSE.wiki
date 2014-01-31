Last Updated: January 28, 2013

<hr>

**I. Merging Pull Requests** <br>
Merge pull requests throughout the week. Merge pull requests in the order they were created. Also, if someone makes a pull request, it is fair game to pull. This means that no one should be making a pull request unless it is 100% ready to be pulled.

When merging a pull request...
<ol>
<li>Check if pull request is pushed to master (isensedev:master).
<ul>
<li>Should say something like, “gitusername wants to merge x commits into isensedev:master from gitusername:branchname”</li>
</ul>
</li>
<li>Verify pull request passes tests on Travis.
<ul>
<li>On the GitHub issue, red box means fail, green box means pass, and yellow box means in process.</li>
<li>This information is also on Travis (https://travis-ci.org/). Sign in using GitHub credentials and go to isenseDev/rSENSE repository.</li>
</ul>
</li>
<li>If pull request does NOT pass tests on Travis, click the job on Travis and determine what went wrong. Write a top level comment or add a comment on a specific line in the pull request to alert the person who the coded it to fix the problem OR fix it yourself. STOP HERE.</li>
<li>If pull request does pass, verify the code is doing what you want it to do.
<ul>
<li>Don’t pull console.logs unless fatal something is occurring (handler of exception for page)</li>
<li>Don’t pull anything with more than 1 inline style</li>
</ul>
</li>
<li>Merge pull request.</li>
<li>Mark the corresponding issue “In-Testing.”</li>
<li>Make a note to testers if what needs to be tested is not obvious.</li>
</ol>

<b>II. Push to dev</b>
<ol>
<li>ssh rsense@rsense-dev.cs.uml.edu</li>
<li>cd rSENSE</li>
<li>git pull origin master</li>
</ol>

<b>III. Mobile people do testing</b><br>

<b>IV. Post-testing</b><br>
<ol>
<li>Go through testing results and make judgments on what to do next.
<ul>
<li>Possibly create new bugs or fix things.</li>
<li>Note when an issue failed testing.</li>
<li>Close all pull requests that have been marked “In-Testing,” have been tested, and are correctly implemented.</li>
</ul>
</li>
</ol>

<b>V. Push to live</b><br>
<ol>
<li>While still logged into rsense@rsense-dev.cs.uml.edu, run git describe --tags (to view tags)</li>
<li>git tag v4.1 (to add new tag name)</li>
<li>git push tag v4.1 (new tag for release)</li>
<li>git push tags --tags</li>
<li>logout</li>
<li>ssh rsense@rsense.cs.uml.edu</li>
<li>cd rSENSE</li>
<li>git status</li>
<li>git checkout <uncommitted files></li>
<li>git checkout v.4.0 (last release tag)</li>
<li>cd ..</li>
<li>Run ./deploy.rb v4.1 (current release tag)</li>
<li>Poke fun at live to make sure stuff actually works.</li>
</ol><br>

<hr>

<b>Removing a bag tag that’s been pushed</b><br>
git tag -d v# removes bad tag<br>
git status<br>
git diff FILENAME<br>
git checkout FILENAME<br>

(FILENAME=name of the file that’s causing problems; this happens a lot with Android)<br>

<hr>

<b>Dev</b><br>
rsense-dev.cs.uml.edu

<b>Live</b><br>
rsense.cs.uml.edu which redirects to
isenseproject.org