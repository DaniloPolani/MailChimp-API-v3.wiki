# MailChimp Campaigns

A campaign contains the content of your email and from MailChimp you can retrieve its stats.

***

### Set Campaign ID

**Method**: `setCampaign( string $campaignId* )`  
**Param**: _string_ $campaignId  
**Return**: _$this_ Instance  
**Example**:  

    $mailchimp->setCampaign( '<MY-CAMPAIGN-ID>' );
    if ( $mailchimp->fetch()->response == 'success' ) echo 'Ok!';

***

### Get current Campaign ID

**Method**: `getCampaign()`  
**Return**: string  
**Example**:  

    $campaignId = $mailchimp->getCampaign();

***

### Get campaigns

**Method**: `campaigns( integer $count, array $params )`  
**Param**: _integer_ $count - Number of campaigns to retrieve. **Default**: 0  
**Param**: _array_ $settings - Params to attach. 
**Line**: <https://github.com/DaniloPolani/MailChimp-API-v3/blob/master/src/Mailchimp.php#L476>  
**Reference**: <http://developer.mailchimp.com/documentation/mailchimp/reference/campaigns/#read-get_campaigns>  
**Return**: _$this_ Instance  
**Example**:  

    $campaigns = $mailchimp->campaigns( 5 )->fetch();
    print_r( $campaigns->details->campaigns );

***

### Create campaign (with content)

**Method**: `createCampaign( array $settings, string $listId, string $type, array $other_fields )`  
**Param**: _array_ $settings (opt.) - Settings. If empty, those of the last list created will be used. You can also overwrite values of the last used. Reference below.  
**Param**: _string_ $listId (opt.) - If empty, it will be the last used or set by setList() 
**Param**: _string_ $type (opt.) - Type of the campaign. regular | plaintext | absplit | rss | variate. **Default**: regular  
**Param**: _array_ $other_fields - Other fields to attach. Reference below.  
**Line**: <https://github.com/DaniloPolani/MailChimp-API-v3/blob/master/src/Mailchimp.php#L503>  
**Reference**: <http://developer.mailchimp.com/documentation/mailchimp/reference/campaigns/#create-post_campaigns>  
**Return**: _$this_ Instance  
**Example**:  
   
   $defaults = [ ... ]; // Array with default values
   $content = " Lorem ipsum..."; // Content of the campaign

   $campaign = $mailchimp->setList( '<MY-LIST-ID>' )
       ->createCampaign([
           'reply_to' => 'newsletter@my-company.com'
        ] + $defaults )
        ->withContent( $content );
        
    if ( $campaign->response == 'error' ) {
        
        echo 'Error text: ' . $campaign->text;
        echo '<br />Error details: ' . $campaign->details;
        echo '<br />Error complete info:<br />';
        print_r( $campaign->complete );
        exit;

    }

    echo 'Campaign ID: ' . $campaign->id;

***

### Send campaign

**Method**: `send( string $campaignId )`  
**Param**: _string_ $campaignId (opt.) - If empty, it will be the last used or set by setCampaign()   
**Line**: <https://github.com/DaniloPolani/MailChimp-API-v3/blob/master/src/Mailchimp.php#L612>  
**Return**: _$this_ Instance  
**Example**:  

    $res = $mailchimp->setCampaign( '<YOUR-CAMPAIGN-ID>' )->send()->fetch();
    if ( $res->response == 'success' ) echo 'Campaign sent successfully.';

***

### Delete campaign

**Method**: `deleteCampaign( string $campaignId )`  
**Param**: _string_ $campaignId (opt.) - If empty, it will be the last used or set by setCampaign()   
**Line**: <https://github.com/DaniloPolani/MailChimp-API-v3/blob/master/src/Mailchimp.php#L641>  
**Return**: _$this_ Instance  
**Example**:  

    $res = $mailchimp->deleteCampaign( '<YOUR-CAMPAIGN-ID>' )->fetch();
    if ( $res->response == 'success' ) echo 'Campaign deleted successfully.';

**Alternative method**  

If you are using chaining methods started with setCampaign() and never used list methods, you can do this:

    $mailchimp->setCampaign( '<YOUR-CAMPAIGN-ID>' );
    ...
    $mailchimp->delete();
