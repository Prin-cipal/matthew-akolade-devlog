WhatsApp Front Desk

An automated first point of contact for businesses receiving enquiries on WhatsApp.

The problem

Small businesses lose enquiries to timing, not to price. A message arrives at 9pm, nobody is free, and by morning the customer has gone elsewhere. The owner concludes the marketing failed when the handling failed.

What it does

Incoming WhatsApp messages are received by webhook and routed through n8n. The system answers the enquiry, asks the questions that actually need answering before a human can quote, and writes the result into a database or CRM. A person is notified with the conversation already summarised and the details already captured.

Stack

WhatsApp Business API, n8n for orchestration, a language model for the conversation, Airtable or Supabase for storage, with a CRM write where the client already runs one.

The part most builds get wrong

WhatsApp allows free-form replies only inside a twenty four hour window after the customer's last message. Outside that window, every outbound message must use a template approved by Meta in advance.

This matters because follow-up is the whole value of the system, and follow-up usually happens outside that window. A build that ignores it works perfectly in testing and then silently fails on every reminder sent the next day. The fix is to design the template set first, submit for approval early, and treat the window as a constraint on the conversation design rather than an implementation detail.

What it does not do

It does not replace the person. It handles the first exchange and the capture, and it hands over. Anything involving price, commitment or judgment goes to a human by design, not by limitation.

Lessons

Design around the platform's rules before building the conversation, not after. Capture the information a human will need, not the information the bot can get. Assume the customer will say something unexpected in the first message, because they usually do.
