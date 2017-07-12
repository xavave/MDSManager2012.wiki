<div class="WikiHolder">

        
            <div id="WikiContent" class="WikiContent">
                
<div class="wikidoc">
<h1>Pre requisites</h1>
<p>Microsoft Master Data Services installed.</p>
<p>At least two instances are required to use export and import of users, groups and privileges.</p>
<h1>Instructions</h1>
<p>please extract the zip content in a new folder<br>
(the tool will save a configuration file in this folder)<br>
Recommended: Run as administrator<br>
<br>
When running the app for the first time, you will have to create a MDS connection config (just fill in the textboxes in the connection manager and click save)<br>
then in the main form, you can click on "connect" button and enjoy!</p>
<h1>Summary of changes</h1>
<p>Update 2013-06-21: updated Model diagram manager, added documentation page :&nbsp;<a href="https://mdsmanager.codeplex.com/wikipage?title=model%20diagram%20manager&amp;version=1">https://mdsmanager.codeplex.com/wikipage?title=model%20diagram%20manager&amp;version=1</a></p>
<p>Update 2011-03-07 :* <br>
bug fixes<br>
added external configuration File : <strong>configuration.config</strong><br>
added TreeView Display of model (still in dev)<br>
<img src="http://img96.imageshack.us/img96/5067/screenshot073l.jpg" alt=""><br>
added Connection Parameters (<strong>username, domain, password, stored encrypted in configuration file</strong>)<br>
<img src="http://img402.imageshack.us/img402/5350/screenshot072qc.jpg" alt=""><br>
<br>
<em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em><em></em>_<br>
new version:<br>
- You can now update member Name (working)<br>
- You can also delete all members from a specific entity (new delete button in the bottom right)<br>
- added a refresh button for Models<br>
note: when you export subscription views, they 're saved in C:\<br>
<br>
<img src="http://img808.imageshack.us/img808/1339/screenshot069h.jpg" alt=""></p>
</div>
<div></div>

            </div>
        
                <p>Last edited <span class="smartDate" title="21/06/2013 09:16:05" localtimeticks="1371831365">Jun 21, 2013 at 9:16 AM</span> by <a id="wikiEditByLink" href="https://www.codeplex.com/site/users/view/xavave">xavave</a>, version 20</p>
            
                <div id="Comments">
                    

<script type="text/javascript">
    var commentCount = 0;
    function addComment() {
        var input = $('#Comment');
        input.val($.trim(input.val()));
        if (MvcValidation_Validate('AddComment')) {
            CodePlex.UpdateProgress.show();
            $.post('https://mdsmanager.codeplex.com/wikipage/comment', { Comment: input.val(), title: $('#WikiTitle').val() }, function(data, textStatus) {
                if (textStatus == 'success') {
                    if(commentCount++ == 0)
                        $('#wikiCommentsEmpty').empty();
                    $('#wikiComments').append(data);
                    input.val('');
                }
                CodePlex.UpdateProgress.hide();
            });
        }
    }
    function deleteComment(id) {
        if (confirm('Are you sure you want to delete this comment?')) {
            CodePlex.UpdateProgress.show();
            $.ajax({
                type: 'DELETE',
                url: 'https://mdsmanager.codeplex.com/wikipage/comment' + '/' + id,
                success: function() {
                    $('#comment' + id).empty();
                    CodePlex.UpdateProgress.hide();
                },
                error: function() { CodePlex.UpdateProgress.hide(); }
            });
        }
    }
</script>

<div id="CommentsAnchor">
    <h2>Comments</h2>
    <div id="wikiComments">
        
            <div id="wikiCommentsEmpty">No comments yet.<br><br></div>
        
    </div>
    
        <div id="addComment">
            <a id="SignInToAddCommentLink" href="https://www.codeplex.com/site/login?RedirectUrl=https%3a%2f%2fmdsmanager.codeplex.com%2fdocumentation%3fFocusElement%3dComment">Sign in to add a comment</a>
        </div>
    
</div>
                </div>
            
    </div>
