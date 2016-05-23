# MailChimp Lists

In a list, you can store email addresses and contact information about your subscribers.

***

### Set List ID

**Method**: `setList( string $listId* )`  
**Param**: _string_ $listId  
**Return**: _$this_ Instance  
**Example**:  

    $mailchimp->setList( '<MY-LIST-ID>' );
    if ( $mailchimp->fetch()->response == 'success' ) echo 'Ok!';

***

### Get current List ID

**Method**: `getList()`  
**Return**: string  
**Example**:  

    $listId = $mailchimp->getList();

***

### Get lists

**Method**: `lists( integer $count, array $params )`  
**Param**: _integer_ $count - Number of lists to retrieve. **Default**: 0  
**Param**: _array_ $settings - Params to attach. 
**Line**: <https://github.com/DaniloPolani/MailChimp-API-v3/blob/master/src/Mailchimp.php#L164>  
**Reference**: <http://developer.mailchimp.com/documentation/mailchimp/reference/lists/#read-get_lists>  
**Return**: _$this_ Instance  
**Example**:  

    $lists = $mailchimp->lists( 5 )->fetch();
    print_r( $lists->details->lists );

***

### Create list

**Method**: `createList( string $name*, array $contact*, array $campaign_defaults*, string $permission_reminder, boolean $email_type_option, array $other_fields )`  
**Param**: _string_ $name - Name of the list.  
**Param**: _array_ $contact - Array with contact information. Reference below.  
**Param**: _array_ $campaign_defaults - Campaign defaults values. Reference below.  
**Param**: _string_ $permission_reminder - Text to explain why the user is receiving the email. **Default**: "You are receiving this email for your subscription to the newsletter on the website"  
**Param**: _boolean_ $email_type_option - It allows the user to choose whether to view the email in HTML or Plain Text. **Default**: false  
**Param**: _array_ $other_fields - Other fields to attach. Reference below.  
**Line**: <https://github.com/DaniloPolani/MailChimp-API-v3/blob/master/src/Mailchimp.php#L195>  
**Reference**: http://developer.mailchimp.com/documentation/mailchimp/reference/lists/#create-post_lists  
**Return**: _$this_ Instance  
**Example**:  

    $contact_info = [ 'company' => 'My Company Name', 'address1' => 'Full Address', 'city' => 'Rome', 'state' => 'RM', 'zip' => '00100', 'country' => 'Italy' ];
    $campaign_defaults = [ 'from_name' => 'My Company Name', 'from_email' => 'newsletter@my-company.com', 'subject' => 'Newsletter from My Company', 'language' => 'English' ];
    
    $list = $mailchimp->createList( 'My first list', $contact_info, $campaign_defaults )->fetch();
    if ( $list->response == 'error' ) {
    
      echo 'Error text: ' . $list->text;
      echo '<br />Error details: ' . $list->details;
      echo '<br />Error complete info:<br />';
      print_r( $list->complete );
      exit;
    
    }
    
    echo 'List ID: ' . $list->id;

***

### Delete list

**Method**: `deleteList( string $listId )`  
**Param**: _string_ $listId - If empty, it will be the last used or set by setList()   
**Line**: <https://github.com/DaniloPolani/MailChimp-API-v3/blob/master/src/Mailchimp.php#L303>  
**Return**: _$this_ Instance  
**Example**:  

    $res = $mailchimp->deleteList( '<YOUR-LIST-ID>' )->fetch();
    if ( $res->response == 'success' ) echo 'List deleted successfully.';

**Alternative method**  

If you are using chaining methods started with setList() and never used campaign methods, you can do this:

    $mailchimp->setList( '<YOUR-LIST-ID>' );
    ...
    $mailchimp->delete();
