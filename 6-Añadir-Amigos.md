![](http://fdzeta.com/subir/images/t5dX.png)

## DESCRIPCIÓN
***

En esta vista podemos obtener una lista con un listView de los usuarios registrados en nuestra aplicación los cuales podremos añadir como amigos y nos aparecerán en nuestro GridView  de amigos actuales viendo su avatar. Se añadirán a traves de un check box pulsando sobre los usuarios disponibles  y que queremos añadir.

Tambien hemos implementarlo  para ver los usuarios registrados con un gridView.

## LAYOUT
***


![](http://i63.tinypic.com/2ev562s.png)

![](http://i68.tinypic.com/10olevn.png)

## CÓDIGO
***

 protected void onListItemClick(ListView l, View v, int position, long id) {
        super.onListItemClick(l, v, position, id);

        Context context = getApplicationContext();
        CharSequence text = "Amigo añadido!";
        CharSequence text2 = "Amigo borrado!";
        int duration = Toast.LENGTH_SHORT;

        if (getListView().isItemChecked(position)) {
            // add the friend
            mFriendsRelation.add(mUsers.get(position));
            Toast toast = Toast.makeText(context, text, duration);
            toast.show();
        }
        else {
            // remove the friend
            mFriendsRelation.remove(mUsers.get(position));
            Toast toast = Toast.makeText(context, text2, duration);
            toast.show();
        }

        mCurrentUser.saveInBackground(new SaveCallback() {
            @Override
            public void done(ParseException e) {
                if (e != null) {
                    Log.e(TAG, e.getMessage());
                }
            }
        });
    }

    private void addFriendCheckmarks() {
        mFriendsRelation.getQuery().findInBackground(new FindCallback<ParseUser>() {
            @Override
            public void done(List<ParseUser> friends, ParseException e) {
                if (e == null) {
                    // list returned - look for a match
                    for (int i = 0; i < mUsers.size(); i++) {
                        ParseUser user = mUsers.get(i);

                        for (ParseUser friend : friends) {
                            if (friend.getObjectId().equals(user.getObjectId())) {
                                getListView().setItemChecked(i, true);
                            }