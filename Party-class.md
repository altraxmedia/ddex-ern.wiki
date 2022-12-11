When sending messages, you must specify who is the sender and who is the recipient, the Party class is responsible for this.

```php
/*
    CLASS: Party

    CLASS MEMBERS:
    (string) partyId: DPID
    (string) partyName: Legal name of company
    (string) tradingName: Trading name (in necessary)
*/

class Party
{
    public $partyId = '';
    public $partyName = '';
    public $tradingName = '';
}
```
In ERN, you can specify three participants, the sender on whose behalf the message is sent, and the recipient of the message. To specify them, you need to create a variable with a class declaration in which you can enter the required fields.
```php
$sender = new Party;
$recipient = new Party;

$sender->partyId = 'PADPIDA3897722461G';
$sender->partyName = 'Sender';

$recipient->partyId = 'PADPIDA3897722461G';
$recipient->partyName = 'Recipient';
```
**DPID must to be without hyphens!**