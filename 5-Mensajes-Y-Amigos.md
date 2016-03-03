![](http://fdzeta.com/subir/images/t5dX.png)

## DESCRIPCIÓN
***



Nos encontramos en la parte principal y mas importante de la aplicación en  este layout  podemos observar dos partes : Mensajes recibidos y Amigos podemos movernos de una opción u otra con un menú tab.
También en la parte superior en el action bar podemos ver varios iconos:
* El icono de la cámara que nos dará acceso para enviar nuestras fotos o videos (tanto si disponemos de ellos en nuestro dispositivo como si que queremos hacerlo en el mismo momento) también podemos ver que esta la opción de enviar mensajes de texto algo que se encuentra en desarrollo.
* El icono que nos dará la opción de editar nuestros amigos 
* Desloguearnos y salir así de nuestra sesión.


### * Mensajes recibidos :

todos los mensajes los cuales hemos recibido de nuestros amigos  ya sean videos o fotos .Estos mensajes se eliminaran automáticamente a los 10 segundos de que hayan sido visualizados.
Estarán organizados según la fecha de llegada .
Se podrá visualizar desde la vista previa a traves de una imagen si se trata de una foto o un video

### * Amigos:

Conjunto de usuarios registrados en nuestra aplicación los cuales anteriormente hemos añadido a nuestra lista de amigos. Los observamos a traves de un gridView y con su avatar obtenido desde gravatar algo que queda muy amigable para el usuario.


## LAYOUT
***

![](http://i66.tinypic.com/71ie5e.png)

![](http://i68.tinypic.com/140dnrc.png)

![](http://i63.tinypic.com/zwz3py.png)


## CÓDIGO
***

### Mensajes

    convertView = LayoutInflater.from(mContext).inflate(R.layout.message_item, null);
                holder = new ViewHolder();
                holder.iconImageView = (ImageView)convertView.findViewById(R.id.messageIcon);
                holder.nameLabel = (TextView)convertView.findViewById(R.id.senderLabel);
                holder.timelabel =(TextView)convertView.findViewById(R.id.timelabel) ;
                convertView.setTag(holder);
            }
            else {
                holder = (ViewHolder)convertView.getTag();
            }

            ParseObject message = mMessages.get(position);

            Date createdAt = message.getCreatedAt();
            long now = new Date().getTime();
            String convertedDate = DateUtils.getRelativeTimeSpanString(createdAt.getTime(),
                    now,DateUtils.SECOND_IN_MILLIS).toString();

            
            holder.timelabel.setText(convertedDate);


            if (message.getString(ParseConstants.KEY_FILE_TYPE).equals(ParseConstants.TYPE_IMAGE)) {
                holder.iconImageView.setImageResource(R.drawable.ic_picture);
            }
            else {
                holder.iconImageView.setImageResource(R.drawable.ic_video);
            }
            holder.nameLabel.setText(message.getString(ParseConstants.KEY_SENDER_NAME));

            return convertView;
        }

        private static class ViewHolder {
            ImageView iconImageView;
            TextView nameLabel;
            TextView timelabel;
        }

### Amigos

                         Bundle savedInstanceState){
        View rootView=inflater.inflate(R.layout.fragment_friends,container,false);
        ProgressBar spinner=(ProgressBar) rootView.findViewById(R.id.progressBar);
        spinner.setVisibility(View.GONE);

         mGridView =(GridView)rootView.findViewById(R.id.friendGrid);

        TextView emptyTextView =(TextView)rootView.findViewById(android.R.id.empty);
        mGridView.setEmptyView(emptyTextView);

        return rootView;
    }

    @Override
    public void onResume() {
        super.onResume();

        mCurrentUser = ParseUser.getCurrentUser();
        mFriendsRelation = mCurrentUser.getRelation(ParseConstants.FRIENDS_RELATION);

        getActivity().setProgressBarIndeterminateVisibility(true);

        ParseQuery<ParseUser> query = mFriendsRelation.getQuery();
        query.addAscendingOrder(ParseConstants.USERNAME);
        query.findInBackground(new FindCallback<ParseUser>() {
            @Override
            public void done(List<ParseUser> friends, ParseException e) {
                getActivity().setProgressBarIndeterminateVisibility(false);

                if (e == null) {
                    mFriends = friends;

                    String[] usernames = new String[mFriends.size()];
                    int i = 0;
                    for (ParseUser user : mFriends) {
                        usernames[i] = user.getUsername();
                        i++;
                    }
                    if (mGridView.getAdapter() == null) {
                        UserAdapter adapter = new UserAdapter(getActivity(), mFriends);

                        mGridView.setAdapter(adapter);
                    } else {

                        ((UserAdapter)mGridView.getAdapter()).refill(mFriends);
                    }

