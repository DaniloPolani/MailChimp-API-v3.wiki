# MailChimp Campaigns

A campaign contains the content of your email and from MailChimp you can retrieve its stats.

***

### Subscribe member to a list

**Method**: `subscribe( string $email, string $status, array $fields, int $listId )`  
**Param**: _string_ $email - Email to subscribe. If empty, it will be the last used.  
**Param**: _string_ $status - Status of the member. Can be _subscribed_, _pending_, _unsubscribed_ or _cleaned_. **Default**: pending  
**Param**: _array_ $fields - Fields to attach, for example FNAME and LNAME. Must be an associative array.  
**Param**: _int_ $listId - If empty, it will be the last used or set by setList()  
**Line**: <https://github.com/DaniloPolani/MailChimp-API-v3/blob/master/src/Mailchimp.php#L382>  
**Return**: _$this_ Instance  
**Example**:  

    $mailchimp->setList( '<MY-LIST-ID>' )->subscribe( 'me@example.com', 'subscribed' );
    if ( $mailchimp->fetch()->response == 'success' ) echo 'Ok!';

***

### Unsbuscribe member from a list

**Method**: `unsubscribe( string $email, int $listId )`  
**Param**: _string_ $email - Email to subscribe. If empty, it will be the last used.  
**Param**: _int_ $listId - If empty, it will be the last used or set by setList()  
**Line**: <https://github.com/DaniloPolani/MailChimp-API-v3/blob/master/src/Mailchimp.php#L435>  
**Return**: _$this_ Instance  
**Example**:  

    $mailchimp->setList( '<MY-LIST-ID>' )->unsubscribe( 'me@example.com' );
    if ( $mailchimp->fetch()->response == 'success' ) echo 'Ok!';

***

### Check if member is in a list

**Method**: `inList( string $email, int $listId )`  
**Param**: _string_ $email - Email to subscribe. If empty, it will be the last used.  
**Param**: _int_ $listId - If empty, it will be the last used or set by setList()  
**Line**: <https://github.com/DaniloPolani/MailChimp-API-v3/blob/master/src/Mailchimp.php#L334>  
**Return**: boolean  
**Example**:  

    var_dump($mailchimp->inList( 'me@example.com', '<MY-LIST-ID>' ));

***