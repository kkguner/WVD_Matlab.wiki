function [wigX,t,f,outinput_vhdl_only] = pwvd_yt_v2_Kani_ups_PILOT(x,fs,N,W,q)
%% 
% x  =input signal; 
% fs =sampling frequency ;
% N  =FFT length; 
% W  =pseudo window length 
% q  =window type 0=rectangular
%               1=hamming
%               2=hanning
%               3=blackman
%               4=flattop
%%
% Taylan Ozgur GULUM & Ahmet Yasin Erdogan
% 09504205
% 
% Yildiz Technical University
% Institute of Applied Sciences
% Elektronics and Communications Department PhD Program
%
% In this application of Pseudo Wigner-Ville Distribution
% the input signal is upsampled by 2. Then the resulting FFT has both the
% negative and positive frequency components. The positive frequency
% component is cropped for the last WVD image.
%% WIGNER-VILLE DISTRIBUTION
% f1=20e6;
% B=6e6;
% Fs=100e6;
% NoofSamples=1024;
% Tm=NoofSamples/Fs;
% A=1.0;
% t = 0:1/Fs:(NoofSamples-1)/Fs;
% xcos=(A)*cos(2*pi*((f1-B/2)*t + (B/(2*Tm))*(t.*t)));%Normalde sadece bu yani I var.
% x=xcos';
% N=1024;
% W=1024;
% fs=Fs;
% q=0;

sig1 = x(1:1024,:);
% We take the input signal and upsample it by 2. So now we have 2048
% samples for this example.
% sig = interp(sig1,2);
% N kadar ornek içinde ornekler ikili olarak upsample ediliyor
sig1ups=zeros(2*N,1);
for idxsample=1:N
    sig1ups(2*idxsample-1:2*idxsample)=sig1(idxsample); %Tekil ornekler gercek ornekler
end
sig=sig1ups;

L = length(sig1);
% We create a 2048 length zero vector.
zp = zeros(2*L,1);

% For WVD representation we double fft length (2048) and window length.
N = 2*N;
W = 2*W;

mask = zeros(N,1);
if q==0
    mask((N/2-W/2+1:N/2+W/2)) = 1;
else if q==1
        mask((N/2-W/2+1:N/2+W/2)) = hamming(W);
    else if q==2
            mask((N/2-W/2+1:N/2+W/2)) = hann(W);
        else if q==3
                mask((N/2-W/2+1:N/2+W/2)) = blackman(W);
            else
                mask((N/2-W/2+1:N/2+W/2)) = flattopwin(W);
            end
        end
    end
end

% We have a vector with 4096 length here. First 2048 are zeros, last 2048
% are upsampled signal samples.
x1 = [zp;sig];
x2 = circshift([flipud(sig);zp],1); %Burada +1 ile örnekler sağa kayıyor. Yani 1. örnek 0, 2. örnek ise eski 1. örnek oluyor. 

out = zeros(N,L); %% 2048x1024 luk bir array. Yani fft boyutu 1024 ornege karsi 2048 olacak
%%
for i=1:L
    outinput1 = circshift(x1,(-(2*i)+2));
    outinput2 = circshift(conj(x2),(2*i-2));
    outinput = outinput1.*outinput2;
    outinput_vhdl=floor(outinput/(2^14));
    %out(:,i) = fftshift(outinput(2*L-N/2+1:2*L+N/2).*mask);
    out(:,i) = fftshift(outinput_vhdl(2*L-N/2+1:2*L+N/2).*mask); %fftshift yapilmazsa sinc dalga formu olusmuyor ve negatif 
                                                                 %degerler de pozitif degerler kadar buyuyor
    %out(:,i) = (outinput(2*L-N/2+1:2*L+N/2).*mask); % fftshift isleminin real sonuc üretmeye etkisi yok.
    if i==513
        silbeni=5;
        outinput_vhdl_only=outinput_vhdl(2*L-N/2+1:2*L+N/2).*mask;
    end
end
%%
wigX1 = real(fft(out));
wigX = wigX1(1:N/2,:);
t = (1:1024)/fs;
f = (0:(N/2-1))*(fs/2);
