# SQS Examples:
- Amazon Generated

```java
package com.amazonaws.samples;

import java.util.List;
import java.util.Map.Entry;

import com.amazonaws.AmazonClientException;
import com.amazonaws.AmazonServiceException;
import com.amazonaws.auth.AWSCredentials;
import com.amazonaws.auth.profile.ProfileCredentialsProvider;
import com.amazonaws.regions.Regions;
import com.amazonaws.services.sqs.AmazonSQS;
import com.amazonaws.services.sqs.AmazonSQSClientBuilder;
import com.amazonaws.services.sqs.model.CreateQueueRequest;
import com.amazonaws.services.sqs.model.DeleteMessageRequest;
import com.amazonaws.services.sqs.model.DeleteQueueRequest;
import com.amazonaws.services.sqs.model.Message;
import com.amazonaws.services.sqs.model.ReceiveMessageRequest;
import com.amazonaws.services.sqs.model.SendMessageRequest;

public class SimpleQueueServiceSample {

    public static void main(String[] args) throws Exception {

        ProfileCredentialsProvider credentialsProvider = new ProfileCredentialsProvider();
        try {
            credentialsProvider.getCredentials();
        } catch (Exception e) {
            throw new AmazonClientException(
                    "Cannot load the credentials from the credential profiles file. " +
                    "Please make sure that your credentials file is at the correct " +
                    "location (C:\\Users\\XXX\\.aws\\credentials), and is in valid format.",
                    e);
        }

        AmazonSQS sqs = AmazonSQSClientBuilder.standard()
                               .withCredentials(credentialsProvider)
                               .withRegion(Regions.US_WEST_2)
                               .build();

        System.out.println("===========================================");
        System.out.println("Getting Started with Amazon SQS");
        System.out.println("===========================================\n");

        try {
            // Create a queue
            System.out.println("Creating a new SQS queue called MyQueue.\n");
            CreateQueueRequest createQueueRequest = new CreateQueueRequest("MyQueue");
            String myQueueUrl = sqs.createQueue(createQueueRequest).getQueueUrl();

            // List queues
            System.out.println("Listing all queues in your account.\n");
            for (String queueUrl : sqs.listQueues().getQueueUrls()) {
                System.out.println("  QueueUrl: " + queueUrl);
            }
            System.out.println();

            // Send a message
            System.out.println("Sending a message to MyQueue.\n");
            sqs.sendMessage(new SendMessageRequest(myQueueUrl, "This is my message text."));

            // Receive messages
            System.out.println("Receiving messages from MyQueue.\n");
            ReceiveMessageRequest receiveMessageRequest = new ReceiveMessageRequest(myQueueUrl);
            List<Message> messages = sqs.receiveMessage(receiveMessageRequest).getMessages();
            for (Message message : messages) {
                System.out.println("  Message");
                System.out.println("    MessageId:     " + message.getMessageId());
                System.out.println("    ReceiptHandle: " + message.getReceiptHandle());
                System.out.println("    MD5OfBody:     " + message.getMD5OfBody());
                System.out.println("    Body:          " + message.getBody());
                for (Entry<String, String> entry : message.getAttributes().entrySet()) {
                    System.out.println("  Attribute");
                    System.out.println("    Name:  " + entry.getKey());
                    System.out.println("    Value: " + entry.getValue());
                }
            }
            System.out.println();

            // Delete a message
            System.out.println("Deleting a message.\n");
            String messageReceiptHandle = messages.get(0).getReceiptHandle();
            sqs.deleteMessage(new DeleteMessageRequest(myQueueUrl, messageReceiptHandle));

            // Delete a queue
            System.out.println("Deleting the test queue.\n");
            sqs.deleteQueue(new DeleteQueueRequest(myQueueUrl));
        } catch (AmazonServiceException ase) {
            System.out.println("Caught an AmazonServiceException, which means your request made it " +
                    "to Amazon SQS, but was rejected with an error response for some reason.");
            System.out.println("Error Message:    " + ase.getMessage());
            System.out.println("HTTP Status Code: " + ase.getStatusCode());
            System.out.println("AWS Error Code:   " + ase.getErrorCode());
            System.out.println("Error Type:       " + ase.getErrorType());
            System.out.println("Request ID:       " + ase.getRequestId());
        } catch (AmazonClientException ace) {
            System.out.println("Caught an AmazonClientException, which means the client encountered " +
                    "a serious internal problem while trying to communicate with SQS, such as not " +
                    "being able to access the network.");
            System.out.println("Error Message: " + ace.getMessage());
        }
    }
}

```
- Another Example:
```java

import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

import com.amazonaws.AmazonClientException;
import com.amazonaws.auth.profile.ProfileCredentialsProvider;
import com.amazonaws.regions.Regions;
import com.amazonaws.services.sqs.AmazonSQS;
import com.amazonaws.services.sqs.AmazonSQSClientBuilder;
import com.amazonaws.services.sqs.model.CreateQueueRequest;
import com.amazonaws.services.sqs.model.GetQueueAttributesRequest;
import com.amazonaws.services.sqs.model.GetQueueAttributesResult;
import com.amazonaws.services.sqs.model.Message;
import com.amazonaws.services.sqs.model.MessageAttributeValue;
import com.amazonaws.services.sqs.model.ReceiveMessageRequest;
import com.amazonaws.services.sqs.model.SendMessageBatchRequest;
import com.amazonaws.services.sqs.model.SendMessageBatchRequestEntry;
import com.amazonaws.services.sqs.model.SendMessageRequest;
import com.amazonaws.services.sqs.model.SetQueueAttributesRequest;

public class SQSExample {
	
	

	public static void main(String[] args) {
		
		 ProfileCredentialsProvider credentialsProvider = new ProfileCredentialsProvider();
	        try {
	            credentialsProvider.getCredentials();
	        } catch (Exception e) {
	            throw new AmazonClientException(
	                    "Cannot load the credentials from the credential profiles file. " +
	                    "Please make sure that your credentials file is at the correct " +
	                    "location (C:\\Users\\XX\\.aws\\credentials), and is in valid format.",
	                    e);
	        }
	        
	        AmazonSQS sqs= AmazonSQSClientBuilder.standard().withCredentials(credentialsProvider).withRegion(Regions.US_WEST_2).build();
		
	        // Create a standard queue
	        CreateQueueRequest createStandardQueueRequest = new CreateQueueRequest("MYSQS-queue");
	        String standardQueueUrl = sqs.createQueue(createStandardQueueRequest).getQueueUrl();
	        System.out.println(standardQueueUrl);
	        
	        // Create a fifo queue
	        Map<String, String> queueAttributes = new HashMap<String, String>();
	        queueAttributes.put("FifoQueue", "true");
	        queueAttributes.put("ContentBasedDeduplication", "true");

	        CreateQueueRequest createFifoQueueRequest = new CreateQueueRequest("baeldung-queue.fifo").withAttributes(queueAttributes);
	        String fifoQueueUrl = sqs.createQueue(createFifoQueueRequest)
	            .getQueueUrl();

	        System.out.println(fifoQueueUrl);
	        
			// Set up a dead letter queue
			String deadLetterQueueUrl = sqs.createQueue("baeldung-dead-letter-queue").getQueueUrl();
	
			GetQueueAttributesResult deadLetterQueueAttributes = sqs
					.getQueueAttributes(new GetQueueAttributesRequest(deadLetterQueueUrl).withAttributeNames("QueueArn"));
	
			String deadLetterQueueARN = deadLetterQueueAttributes.getAttributes().get("QueueArn");
	
			SetQueueAttributesRequest queueAttributesRequest = new SetQueueAttributesRequest()
					.withQueueUrl(standardQueueUrl).addAttributesEntry("RedrivePolicy",
							"{\"maxReceiveCount\":\"2\", " + "\"deadLetterTargetArn\":\"" + deadLetterQueueARN + "\"}");
	
			sqs.setQueueAttributes(queueAttributesRequest);	        
	        
	        // Send a message to a standard queue
	        Map<String, MessageAttributeValue> messageAttributes = new HashMap<>();

	        messageAttributes.put("AttributeOne", new MessageAttributeValue().withStringValue("This is an attribute")
	            .withDataType("String"));

	        SendMessageRequest sendMessageStandardQueue = new SendMessageRequest().withQueueUrl(standardQueueUrl)
	            .withMessageBody("A simple message.")
	            .withDelaySeconds(30) // Message will arrive in the queue after 30 seconds. We can use this only in standard queues
	            .withMessageAttributes(messageAttributes);

	        sqs.sendMessage(sendMessageStandardQueue);
	        
	        
	     // Send a message to a fifo queue

	        SendMessageRequest sendMessageFifoQueue = new SendMessageRequest().withQueueUrl(fifoQueueUrl)
	            .withMessageBody("FIFO Queue")
	            .withMessageGroupId("baeldung-group-1")
	            .withMessageAttributes(messageAttributes);

	        sqs.sendMessage(sendMessageFifoQueue);
	        
	     // Send multiple messages
	        List<SendMessageBatchRequestEntry> messageEntries = new ArrayList<>();
	        messageEntries.add(new SendMessageBatchRequestEntry().withId("id-1")
	            .withMessageBody("batch-1")
	            .withMessageGroupId("baeldung-group-1"));
	        messageEntries.add(new SendMessageBatchRequestEntry().withId("id-2")
	            .withMessageBody("batch-2")
	            .withMessageGroupId("baeldung-group-1"));

	        SendMessageBatchRequest sendMessageBatchRequest = new SendMessageBatchRequest(fifoQueueUrl, messageEntries);
	        sqs.sendMessageBatch(sendMessageBatchRequest);
	        
	        
	        // Read a message from a queue
	        System.out.println("Read a message from a queue");
	        ReceiveMessageRequest receiveMessageRequest = new ReceiveMessageRequest(fifoQueueUrl).withWaitTimeSeconds(10) // Long polling;
	            .withMaxNumberOfMessages(3); // Max is 10

	        List<Message> sqsMessages = sqs.receiveMessage(receiveMessageRequest)
	            .getMessages();

	        System.out.println(sqsMessages.get(0).getAttributes());
	        System.out.println(sqsMessages.get(0).getBody());
	        System.out.println(sqsMessages.get(1).getBody());
	        System.out.println(sqsMessages.get(2).getBody());
	        
	     // Monitoring
	        GetQueueAttributesRequest getQueueAttributesRequest = new GetQueueAttributesRequest(standardQueueUrl).withAttributeNames("All");
	        GetQueueAttributesResult getQueueAttributesResult = sqs.getQueueAttributes(getQueueAttributesRequest);
	        System.out.println(String.format("The number of messages on the queue: %s", getQueueAttributesResult.getAttributes()
	            .get("ApproximateNumberOfMessages")));
	        System.out.println(String.format("The number of messages in flight: %s", getQueueAttributesResult.getAttributes()
	            .get("ApproximateNumberOfMessagesNotVisible")));
	

	}

}

```
