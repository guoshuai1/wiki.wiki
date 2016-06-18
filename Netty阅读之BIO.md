话不多说，直接上代码
````java
import java.io.IOException;
import java.net.ServerSocket;
import java.net.Socket;

/**
 * Created by guoshuai1 on 2016/6/18.
 */
public class TimeServer {


    public static void main(String[] args) throws IOException {
        int port = 8080;
        if (args != null && args.length > 0) {
            try {
                port = Integer.valueOf(args[0]);
            } catch (NumberFormatException e) {
            }
        }
        ServerSocket serverSocket = null;
        try {
            serverSocket = new ServerSocket(port);
            System.out.println("port :" + port);
            Socket socket = null;

            while (true) {
                socket = serverSocket.accept();
                System.out.println("client in");
                new Thread(new TimeServerHandler(socket)).start();
            }
        } finally {
            System.out.println("finally");
            if (serverSocket != null) {
                System.out.println("server close");
                serverSocket.close();
                serverSocket = null;
            }
        }
    }
}

import java.io.*;
import java.net.Socket;
import java.util.Date;

/**
 * Created by guoshuai1 on 2016/6/18.
 */
public class TimeServerHandler implements Runnable {
    private Socket socket;

    public TimeServerHandler(Socket socket) {
        this.socket = socket;
    }

    @Override
    public void run() {
        BufferedReader in = null;
        PrintWriter out = null;
        try {
            in = new BufferedReader(new InputStreamReader(this.socket.getInputStream()));
            out = new PrintWriter(new OutputStreamWriter(this.socket.getOutputStream()), true);
            String currentTime = null;
            String body = null;
            while (true) {
                body = in.readLine();
                if (body == null)
                    break;
                System.out.println("the time server receive order :" + body);
                currentTime = "TIME".equalsIgnoreCase(body) ? new Date(System.currentTimeMillis()).toString() : "BADORDER";
                out.println(currentTime);
            }
        } catch (IOException e) {
            if (in != null)
                try {
                    in.close();
                } catch (IOException e1) {
                    e1.printStackTrace();
                }
            if (out != null)
                out.close();
            out = null;
            if (this.socket != null)
                try {
                    this.socket.close();
                } catch (IOException e1) {
                    e1.printStackTrace();
                }
            this.socket = null;
        }

    }
}


import java.io.*;
import java.net.Socket;

/**
 * Created by guoshuai1 on 2016/6/18.
 */
public class TimeClient {

    public static void main(String[] args) {
        int port = 8080;
        if (args != null && args.length > 0) {
            try {
                port = Integer.valueOf(args[0]);
            } catch (NumberFormatException e) {
            }
        }

        Socket socket = null;
        BufferedReader in = null;
        PrintWriter out = null;
        try {
            socket = new Socket("127.0.0.1", port);
            in = new BufferedReader(new InputStreamReader(socket.getInputStream()));
            out = new PrintWriter(new OutputStreamWriter(socket.getOutputStream()));
            out.println("TIME");
            //out.flush();
            System.out.println("send order 2 server succeed");
            String resp = in.readLine();
            System.out.println("Now is" + resp);
        } catch (Exception e) {
            e.printStackTrace();
        } finally {
            if (in != null)
                try {
                    in.close();
                } catch (IOException e1) {
                    e1.printStackTrace();
                }
            if (out != null)
                out.close();
            out = null;
            if (socket != null)
                try {
                    socket.close();
                } catch (IOException e1) {
                    e1.printStackTrace();
                }
            socket = null;
        }


    }

}
````
本来打算写一个BIO的例子，结果发现代码运行至readLine挂起。开始以为是没有换行，检查后发现都已经换行（out.print**ln**()）,继续检查，发现TimeClient 并没有刷新缓冲区。导致server端拿不到换行，一直在等待。可以通过调用out.flush();或者new PrintWriter(new OutputStreamWriter(socket.getOutputStream()),true);解决
