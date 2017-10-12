c=[2 1;1 2];
a=chol(c);
x1=randn(1000,2);
x2=randn(1000,2);
y1=x1*a;
y2=x2*a;
y1(:,2)=y1(:,2)+2.3;
y2(:,1)=y2(:,1)+2.3;
y2=[y2 ones(1000,1)]
y2(:,3)=y2(:,3)*-1;
y1=[y1 ones(1000,1)]
y=[y1(:,3);y2(:,3)]

y1=[y1(:,1) y1(:,2)]
y2=[y2(:,1) y2(:,2)]
X=[y1;y2]
X=[X ones(2000,1)]

ii=randperm(2000);
Xtr=X(ii(1:1000),:);
ytr=y(ii(1:1000));
Xts=X(ii(1001:2000),:);
yts=y(ii(1001:2000));


w=randn(3,1)
w0=w
eta=0.005;
revision=0;
accepterror= 100;
while accepterror>6
    revision= revision+1;
    j=ceil(rand*1000);
    judge=ytr(j)*Xtr(j,:)*w;
    judge;
    if (judge<0)
        w=w+(eta*ytr(j)*Xtr(j,:))';
        %w=w+(eta*(ytr(j)-Xtr(j,:)*w)*Xtr(j,:))';
        plot(y1(:,1),y1(:,2),'c.',y2(:,1),y2(:,2),'rx')
        hold on;
        x=-4:6;
        y=-w(2)/w(1)*x+w(3);
        plot(x,y,'b', 'LineWidth',2);
        plot([-4 6], [-4 6],'g', 'LineWidth',2);
        grid on;
        hold off;
        pause(0.1)
    end
    yhtr = Xtr*w;
    test1=ytr.*yhtr<0
    accepterror=100*sum(test1)/1000
end


%plot(y1(:,1),y1(:,2),'c.',y2(:,1),y2(:,2),'rx')
%hold on;
%plot([-w(3)/w(1) 0],[0 -w(3)/w(2)],'b', 'LineWidth',2);
%plot([-w0(3)/w0(1) 0],[0 -w0(3)/w0(2)],'g', 'LineWidth',2);
%plot([-4 4], [-41/16 55/16],'b', 'LineWidth',2);
%grid on;
%hold off;

yhts = Xts*w;
disp([yts yhts]);
test2=yts.*yhts<0
percenterror=100*sum(test2)/1000