All plugin notices are handled and displayed by class [Admin_Notices](https://github.com/constantin-b/codeflavors-vimeo-video-post-lite/blob/master/includes/libs/admin/notice/admin-notices.class.php)

To register a new notice use class [Notice](https://github.com/constantin-b/codeflavors-vimeo-video-post-lite/blob/master/includes/libs/admin/notice/notice.class.php)

### Example

`\Vimeotheque\Admin\Notice\Admin_Notices::instance()->register( new \Vimeotheque\Admin\Notice\Notice( 'the notice message' ) );`