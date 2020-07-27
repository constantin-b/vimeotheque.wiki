All plugin notices are handled and displayed by class [Admin_Notices](https://github.com/constantin-b/codeflavors-vimeo-video-post-lite/blob/master/includes/libs/admin/notice/admin-notices.class.php)

To register a new notice use class [Notice](https://github.com/constantin-b/codeflavors-vimeo-video-post-lite/blob/master/includes/libs/admin/notice/notice.class.php)

### Example

`use Vimeotheque\Admin\Notice\Admin_Notices;`

`use Vimeotheque\Admin\Notice\Notice;`

`Admin_Notices::instance()->register( new Notice( 'the notice message' ) );`