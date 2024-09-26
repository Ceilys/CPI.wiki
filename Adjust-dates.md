import com.sap.gateway.ip.core.customdev.util.Message
import java.text.SimpleDateFormat

def Message processData(Message message) {
	def messageLog = messageLogFactory.getMessageLog(message);
	 messageLog.addCustomHeaderProperty("Step 1", "Done");
	 return message;
}
