The @OnClick annotation simplifies handling clicks. Just supply the id of the view you want to handle the click for. You do not have to implement and set the OnClickListener yourself.

Example:

    @OnClick(id = R.id.button1)
    void clickMe() {
        // Handle 
    }

Note, that the method may also supply a View parameter to access the clicked view.